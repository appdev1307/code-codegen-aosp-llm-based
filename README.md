# RAG Codegen AOSP — LLM-based AAOS HAL Code Generation

LLM-based code generation pipeline for Android Automotive OS (AAOS) Vehicle HAL,
using RAG retrieval, DSPy prompt optimisation, and iterative feedback loops.

Generates complete HAL layer code from VSS (Vehicle Signal Specification) signals:
AIDL interfaces, C++ implementations, SELinux policies, Android.bp build files,
design documents, Android app fragments, and backend servers.

**Target AOSP level: Android 14 (API 34)**
All generated code targets the Android 14 Vehicle HAL API surface. Using a different
AOSP version will cause AIDL interface mismatches and build failures.

## Using the Framework (Final Pipeline)

The released framework is the final pipeline, **C4 Feedback** (`multi_main_c4_feedback.py`).
C1–C3 are kept only to reproduce the design evaluation reported in the paper.
C5 is the integration step: it tests the C4 output in a full Android system.

A typical run has four steps (commands in *Setup & Run* below):

1. Prepare the VSS signal input (`dataset/vss.json`); the pipeline converts it to YAML specifications.
2. Build the ChromaDB knowledge base from the pinned AOSP repositories (step 2).
3. Run the generation pipeline against the locally served model (step 3): `python multi_main_c4_feedback.py`
4. Optionally integrate the output into an AOSP source tree and build the Cuttlefish
   automotive target (*AOSP Source Tree Validation*).

## Generated Artifacts and AOSP Build

One C4 run generates several artifact types from the same VSS signals. The AIDL definitions, C++
services, and SELinux rules are built together in the Android 14 source tree and run on Cuttlefish
(see *C5 — Integration Steps*).

## Architecture

```
C1-C4: VSS Signals → Labelling → YAML Spec → Module Planner → Code Generation → Validation
                                                                      ↑
                                                  RAG (ChromaDB) + DSPy (MIPROv2)

C5 (integration of the C4 output):
    C4 output → multi_main_c5.py → VTS tests ───────────────┐
    C4 output → apply_aosp14_fixes.sh → Android 14 build → Cuttlefish → atest
```

**VHAL Architecture (Android 14 AIDL V3):**
```
VssVehicleHardware : public IVehicleHardware   ← written by VssGlueAgent in C3/C4 (vendor seam)
DefaultVehicleHal  : public BnVehicle          ← AOSP-owned binder layer
```
`VssVehicleHardware` runs inside `DefaultVehicleHal` and forwards each request to the generated
`VehicleHalService{Domain}` classes.

## Pipeline Configurations (Design Evaluation)

C1–C4 are the four configurations compared in the paper's internal evaluation.
Only C4 is the released framework; C1–C3 are retained for reproducing that evaluation.

| Condition | Script | Description |
|-----------|--------|-------------|
| C1 Baseline | `multi_main.py` | Vanilla LLM generation |
| C2 Adaptive | `multi_main_adaptive.py` | Thompson Sampling prompt selection |
| C3 RAG+DSPy | `multi_main_rag_dspy.py` | RAG context + DSPy optimised prompts |
| C4 Feedback | `multi_main_c4_feedback.py` | C3 + post-validation retry loop |

```
        C1 (baseline LLM)
       /                \
  C2 (+ Thompson)    C3 (+ RAG + DSPy)
                         |
        C4 (C3 + feedback loop)
        Note: Thompson in C4 tracks stats only — not active prompt selection
               ↓
        C5 (integration: VTS test generation)
               ↓
        Android Build (GCP VM)
               ↓
        Cuttlefish VTS (atest VtsHalAutomotiveVehicleVss)
```

### C5 — Integration Steps

C5 is not part of the C1–C4 score comparison. It takes the C4 output and checks it in a running
Android 14 system.

| # | Step | Where | Command or script | Details |
|---|------|-------|-------------------|---------|
| 1 | Generate the VTS tests from the C4 output | Colab | `multi_main_c5.py` | Setup & Run, 3c |
| 2 | Copy the C4 output and the tests to the build VM | Colab → GCP | `gcloud storage cp` | Steps 4–5 |
| 3 | Install AIDL, C++, SELinux policy, and service files into the AOSP tree | GCP VM | `apply_aosp14_fixes.sh` | Step 6, [1] |
| 4 | Update the API dump and hash, then build the service and the image | GCP VM | `m` | Step 6, [2]–[9] |
| 5 | Boot Cuttlefish and check the service | GCP VM | `launch_cvd` | Step 7 |
| 6 | Build and run the 7 VTS tests | GCP VM | `mmm`, `atest` | Step 8 |

## Requirements

- **Runtime:** Google Colab A100 High-RAM (recommended) or Linux with NVIDIA GPU (32GB+ VRAM)
- **Model:** Qwen 2.5-coder:32b via Ollama
- **Disk:** ~50 GB (model + AOSP source + ChromaDB)
- **Python:** 3.10+

---

## Setup & Run

### 1. Environment Setup

```bash
# System dependencies
apt-get update -y
apt-get install -y clang checkpolicy zstd

# Install Ollama
export OLLAMA_NUM_PARALLEL=4
curl -fsSL https://ollama.com/install.sh | sh
nohup ollama serve > ollama.log 2>&1 &
sleep 5
ollama pull qwen2.5-coder:32b

# Clone this repo
git clone https://github.com/appdev1307/code-codegen-aosp-llm-based.git
cd code-codegen-aosp-llm-based

# Python dependencies
pip install -r requirements.txt
pip install chromadb sentence-transformers dspy-ai optuna
pip install pyyaml jinja2 fastapi uvicorn pydantic
pip install rank-bm25          # hybrid BM25 retrieval (used by aosp_retriever.py)

# Mount Google Drive for ChromaDB persistence (Colab)
from google.colab import drive
drive.mount('/content/drive')
ln -s /content/drive/MyDrive/chroma_db rag/chroma_db
```

### 2. Build RAG Index from AOSP Source

ChromaDB **must** be built before DSPy so the optimizer bootstraps traces with RAG context.
The indexer automatically excludes HIDL files — only AIDL-compatible code is indexed.

> **Do not re-index if ChromaDB already has 7 collections with chunks.**
> Re-indexing without `--force` skips existing collections automatically.
> Use `--force` only if you need to rebuild from scratch.

```bash
# Shallow-clone AOSP repos pinned to android-14.0.0_r75 (~300 MB total)
git clone --depth=1 -b android-14.0.0_r75 \
    https://android.googlesource.com/platform/hardware/interfaces aosp_source/hardware
git clone --depth=1 -b android-14.0.0_r75 \
    https://android.googlesource.com/platform/system/sepolicy     aosp_source/sepolicy
git clone --depth=1 -b android-14.0.0_r75 \
    https://android.googlesource.com/platform/packages/services/Car aosp_source/car

# Index into ChromaDB with AIDL-only filter (~2 min on GPU)
python -m rag.aosp_indexer --source aosp_source --db rag/chroma_db --force
# Expected: 7 collections, AIDL-only (no HIDL/V2_0 content)

# Verify
python -c "
import chromadb
c = chromadb.PersistentClient('rag/chroma_db')
cols = c.list_collections()
print(f'{len(cols)} collections, {sum(col.count() for col in cols)} total chunks')
for col in cols:
    print(f'  {col.name}: {col.count()} chunks')
"
```

### 3. Run the Framework (Final Pipeline C4)

```bash
# ── DSPy Optimiser (after ChromaDB, before C3) ─────────────────
# Start without a saved cpp program, then optimise all agents
rm -rf dspy_opt/saved/cpp_program/

python dspy_opt/optimizer.py --mipro-auto light --train-size 8 --force
ls dspy_opt/saved/*/program.json | wc -l   # expect: 12 after full optimizer run

# ── C4: Feedback Loop (released framework) ─────────────────────
python multi_main_c4_feedback.py
```

### 3b. Reproduce the Paper's Evaluation (optional)

To reproduce the design evaluation exactly, follow the original order:
C1 → C2 → DSPy → C3 → C4 → C5 (VTS generation → Android Build → VTS)

```bash
# ── C1: Baseline ───────────────────────────────────────────────
python multi_main.py

# ── C2: Adaptive ───────────────────────────────────────────────
python multi_main_adaptive.py

# ── DSPy Optimiser: as in step 3 (after ChromaDB, before C3) ───

# ── C3: RAG + DSPy ─────────────────────────────────────────────
python multi_main_rag_dspy.py

# ── C4: Feedback Loop: as in step 3 ────────────────────────────
```

### 3c. C5: Generate the VTS Tests

```bash
# C4_INPUT selects the C4 output that the tests are generated for
C4_INPUT=output_c4_feedback python multi_main_c5.py
# Output used for integration: output_c5/vts/
#   VtsHalAutomotiveVehicleVss.cpp, VtsHalAutomotiveVehicleVss.xml, Android.bp
```

The integration continues in *AOSP Source Tree Validation* (Steps 1–9). Step 5 shows the upload.

### 4. Analysis & Reporting

```bash
python rescore_all_conditions.py
python compare_matched.py
python analyze_final.py

cat experiments/results/matched_analysis.md
```

### 5. Export

```bash
zip -r thesis_export.zip \
    experiments/ output/ output_adaptive/ output_rag_dspy/ output_c4_feedback/ output_c5/ \
    dspy_opt/saved/ \
    -x "*/.llm_draft/*" "*/latest/*"
```

---

## AOSP Source Tree Validation

Full build validation of generated HAL code against a real Android 14 AOSP source
tree using the Cuttlefish Automotive virtual device.

### Cloud Build with GCP

Use a GCP VM with nested virtualization — no local hardware needed.

#### GCP Account & Billing

New Google Cloud customers get **$300 in free credits** (valid 90 days).

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click **"Start Free"** → sign in with your Google account
3. Enter a credit card for identity verification (you won't be charged)
4. $300 credits are available immediately

#### Create the VM

```bash
gcloud compute instances create aosp-builder-cutterfish \
  --zone=us-central1-a \
  --machine-type=n2-standard-16 \
  --boot-disk-size=500GB \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --enable-nested-virtualization \
  --scopes=cloud-platform \
  --quiet
```

#### Using `screen` (essential for long builds)

```bash
gcloud compute instances start aosp-builder-cutterfish \
  --project=$(gcloud config get-value project) --zone=us-central1-a

gcloud compute ssh aosp-builder-cutterfish \
  --project=$(gcloud config get-value project) --zone=us-central1-a

sudo growpart /dev/sda 1 && sudo resize2fs /dev/sda1 && df -h

screen -S aosp
# If disconnected: screen -r aosp
```

### Step 1 — Install Build Dependencies

```bash
sudo apt update && sudo apt upgrade -y

sudo apt-get install -y git-core gnupg flex bison build-essential \
    zip curl zlib1g-dev libc6-dev-i386 lib32ncurses-dev \
    x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
    libxml2-utils xsltproc unzip fontconfig python3 bridge-utils \
    libvirt-daemon-system

sudo apt install -y git repo git-lfs ccache libncurses5 libtinfo5 \
    android-tools-adb android-tools-fastboot python3 python3-pip curl wget

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
ccache -M 50G
```

### Step 2 — Download AOSP Android 14

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH

mkdir ~/aosp-14-auto && cd ~/aosp-14-auto
repo init -u https://android.googlesource.com/platform/manifest \
    -b android-14.0.0_r75 --depth=1
repo sync -c -j$(nproc) --no-tags

source build/envsetup.sh
lunch aosp_cf_x86_64_auto-trunk_staging-userdebug
```

### Step 3 — Build Cuttlefish Automotive Base Image

```bash
cd ~/aosp-14-auto

# Configure the automotive test list in platform_testing
cd platform_testing
cat > /tmp/automotive_fix.mk << 'EOF'
ifeq ($(BOARD_IS_AUTOMOTIVE), true)
native_tests += \
    libwatchdog_test \
    evsmanagerd_test
endif
EOF
sed -i '/ifeq ($(BOARD_IS_AUTOMOTIVE)/,/endif/d' build/tasks/tests/native_test_list.mk
cat /tmp/automotive_fix.mk >> build/tasks/tests/native_test_list.mk
cd ~/aosp-14-auto

# Sandbox settings for the build
sudo usermod -aG disk $USER && newgrp disk
export SOONG_GENRULE_SANDBOXING=false
sudo modprobe loop
sudo chown root:disk /dev/loop* 2>/dev/null || true
sudo chmod 666 /dev/loop* 2>/dev/null || true

source build/envsetup.sh
lunch aosp_cf_x86_64_auto-trunk_staging-userdebug
m -j$(nproc)
```

### Step 3a — Install Cuttlefish Host Packages

```bash
sudo apt install -y git devscripts equivs config-package-dev \
    debhelper-compat golang libarchive-tools net-tools opus-tools \
    xdg-utils iptables f2fs-tools ebtables

cd ~
git clone https://github.com/google/android-cuttlefish.git
cd android-cuttlefish
git checkout v1.50.1    # pinned — main branch may have Rust build failures
tools/buildutils/build_packages.sh

sudo dpkg -i ./cuttlefish-base_*.deb && sudo apt-get install -f -y
sudo dpkg -i ./cuttlefish-user_*.deb && sudo apt-get install -f -y

sudo usermod -aG kvm,cvdnetwork,render $USER
sudo reboot
```

After reboot:
```bash
groups $USER | grep -o 'kvm\|cvdnetwork\|render'
ls -la /dev/kvm
```

<details>
<summary>Troubleshooting: build_packages.sh fails with Rust errors</summary>

Use a pinned tag: `git checkout v1.50.1`. Check tags: `git tag -l | sort -V | tail -10`
</details>

### Step 4 — Upload Output to GCS

```bash
# Grant VM access (run in Cloud Shell)
gcloud storage buckets add-iam-policy-binding gs://aosp-thesis-temp \
  --member="serviceAccount:$(gcloud projects describe $(gcloud config get-value project) \
    --format='value(projectNumber)')-compute@developer.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"

# Upload from Colab (or local):
# gsutil cp output_c4_feedback.zip gs://aosp-thesis-temp/
# gsutil cp output_c5.zip gs://aosp-thesis-temp/
```

### Step 5 — Download and Build on GCP VM

**On Colab — upload outputs to GCS:**
```python
import shutil
shutil.make_archive("/content/output_c4_feedback", "zip",
                    "/content/code-codegen-aosp-llm-based/output_c4_feedback")
shutil.make_archive("/content/output_c5", "zip",
                    "/content/code-codegen-aosp-llm-based/output_c5")
!gcloud storage cp /content/output_c4_feedback.zip gs://aosp-thesis-temp/
!gcloud storage cp /content/output_c5.zip gs://aosp-thesis-temp/
```

**On GCP VM:**
```bash
screen -S aosp

# Download outputs and integration script
gcloud storage cp gs://aosp-thesis-temp/output_c4_feedback.zip ~/
gcloud storage cp gs://aosp-thesis-temp/output_c5.zip ~/

curl -O https://raw.githubusercontent.com/appdev1307/code-codegen-aosp-llm-based/main/apply_aosp14_fixes.sh
chmod +x ~/apply_aosp14_fixes.sh

curl -O https://raw.githubusercontent.com/appdev1307/code-codegen-aosp-llm-based/main/merge_vehicle_property.py
chmod +x ~/merge_vehicle_property.py

unzip ~/output_c4_feedback.zip -d ~/output_c4
unzip ~/output_c5.zip -d ~/output_c5

cd ~/aosp-14-auto
source build/envsetup.sh
lunch aosp_cf_x86_64_auto-trunk_staging-userdebug
```

**Helper functions:**
```bash
# Reset the AOSP files that apply_aosp14_fixes.sh writes to, so the next C4 run
# (or a clean build) starts from a pristine tree.
#
# apply_aosp14_fixes.sh writes to these AOSP git sub-repos:
#   hardware/interfaces            — AIDL enums, impl/vss/, vhal/Android.bp,
#                                    aidl/Android.bp (frozen flag), fcm_exclude.cpp
#   system/sepolicy                — vendor/vehicle_hal_*.te, vendor/file_contexts
#   device/google/cuttlefish       — device_vendor.mk (VHAL swap),
#                                    device.mk (disabled test modules)
#   platform_testing               — continuous_native_tests.mk
# AOSP uses repo, so each sub-repo is its own git tree → git checkout per repo.
restore_aosp() {
    cd ~/aosp-14-auto

    # 1. Remove generated custom AIDL files (not tracked by git)
    rm -f hardware/interfaces/automotive/vehicle/aidl/android/hardware/automotive/vehicle/VehicleProperty{Adas,Body,Cabin,Chassis,Hvac,Infotainment,Powertrain}.aidl

    # 2. Remove generated VSS impl directory
    rm -rf hardware/interfaces/automotive/vehicle/aidl/impl/vss/

    # 3. Remove SELinux files added by apply script
    rm -f system/sepolicy/vendor/hal_vehicle_vss.te \
          system/sepolicy/vendor/vehicle_hal_*.te \
          system/sepolicy/vendor/file_contexts_vss

    # 4. Reset tracked AOSP files in each sub-repo
    for repo in hardware/interfaces \
                system/sepolicy \
                device/google/cuttlefish \
                platform_testing; do
        if git -C "$repo" rev-parse --git-dir >/dev/null 2>&1; then
            git -C "$repo" checkout -- . && echo "  ✓ reset $repo"
        fi
    done

    # 5. Remove .bak files
    rm -f device/google/cuttlefish/shared/auto/device_vendor.mk.bak*
    find hardware/interfaces/automotive/vehicle/aidl/impl/ \
         -name "*.bak.*" -delete 2>/dev/null || true

    # 6. Restore aidl_property files written by the merge step
    #    (apply_aosp14_fixes.sh [2] updates VehicleProperty.aidl in aidl_property/,
    #     copies to aidl_property/aidl_api/3/ and current/, and updates .hash)
    cd ~/aosp-14-auto/hardware/interfaces
    git checkout HEAD -- \
        automotive/vehicle/aidl_property/android/hardware/automotive/vehicle/VehicleProperty.aidl \
        automotive/vehicle/aidl_property/aidl_api/android.hardware.automotive.vehicle.property/3/android/hardware/automotive/vehicle/VehicleProperty.aidl \
        automotive/vehicle/aidl_property/aidl_api/android.hardware.automotive.vehicle.property/current/android/hardware/automotive/vehicle/VehicleProperty.aidl \
        2>/dev/null || true
    # Restore .hash (if it was tracked; if not, the build will recompute it)
    git checkout HEAD -- \
        automotive/vehicle/aidl_property/aidl_api/android.hardware.automotive.vehicle.property/3/.hash \
        2>/dev/null || true
    cd ~/aosp-14-auto

    echo "✓ AOSP tree restored (emulator VHAL is the default again)"
}
```
```bash
# Discard previous run's build outputs + Cuttlefish runtime + running VM.
# Run this together with restore_aosp before applying a new C4 output.
clean_verify() {
    # $ANDROID_PRODUCT_OUT must be set by lunch before calling this function
    [ -z "$ANDROID_PRODUCT_OUT" ] && echo "ERROR: run lunch first" && return 1

    pkill -9 -f crosvm  2>/dev/null || true
    pkill -9 -f run_cvd 2>/dev/null || true
    cvd reset -y        2>/dev/null || true

    rm -f ~/cuttlefish/instances/cvd-1/*.img 2>/dev/null || true

    rm -f "$ANDROID_PRODUCT_OUT"/vendor/bin/hw/android.hardware.automotive.vehicle@V3-vss-service
    rm -f "$ANDROID_PRODUCT_OUT"/vendor/etc/init/android.hardware.automotive.vehicle@V3-vss-service.rc
    rm -f "$ANDROID_PRODUCT_OUT"/vendor/etc/vintf/manifest/manifest_vss.xml
    rm -f "$ANDROID_PRODUCT_OUT"/super.img \
          "$ANDROID_PRODUCT_OUT"/vendor.img \
          "$ANDROID_PRODUCT_OUT"/vbmeta.img

    echo "✓ build outputs + Cuttlefish runtime cleaned"
}
```

### Step 6 — Apply Generated Files and Full Build

`apply_aosp14_fixes.sh` handles the complete integration in one script — copy AIDL/C++/glue artifacts, merge custom properties into `aidl_property/VehicleProperty.aidl`, update the frozen API hash (version 3), configure SELinux, and point Cuttlefish at the VSS service.

```bash
cd ~/aosp-14-auto
source build/envsetup.sh
lunch aosp_cf_x86_64_auto-trunk_staging-userdebug

cd ~/aosp-14-auto
restore_aosp
clean_verify

# [1] Install the C4 output into the AOSP tree
~/apply_aosp14_fixes.sh ~/output_c4 ~/aosp-14-auto

# [2] Update API dumps
rm -fr out/
m android.hardware.automotive.vehicle-update-api
m android.hardware.automotive.vehicle.property-update-api

# [3] Freeze the property interface (after update-api)
sed -i 's/frozen: false/frozen: true/' ~/aosp-14-auto/hardware/interfaces/automotive/vehicle/aidl_property/Android.bp

# [4] Update hash version 3
cd ~/aosp-14-auto/hardware/interfaces/automotive/vehicle/aidl_property/aidl_api/android.hardware.automotive.vehicle.property/3
{ find ./ -name "*.aidl" -print0 | LC_ALL=C sort -z | xargs -0 sha1sum && echo 2; } | sha1sum | cut -d " " -f 1 | tee .hash
cd ~/aosp-14-auto

# [5] Let the AOSP metadata tool accept properties without Javadoc (before the NDK build)
sed -i 's/            Javadoc doc = maybeComment.get().asJavadocComment().parse();/            if (!maybeComment.get().isJavadocComment()) {\n                System.out.println("skipping non-javadoc property: " + propertyName);\n                continue;\n            }\n            Javadoc doc = maybeComment.get().asJavadocComment().parse();/' \
  hardware/interfaces/automotive/vehicle/tools/generate_emu_metadata/src/com/android/car/tool/EmuMetadataGenerator.java

# [6] Build NDK
m android.hardware.automotive.vehicle.property-V3-ndk

# [7] Verify custom properties in VehicleProperty.h
grep "VEHICLE_CHILDREN" out/soong/.intermediates/hardware/interfaces/automotive/vehicle/aidl_property/android.hardware.automotive.vehicle.property-V3-ndk-source/gen/include/aidl/android/hardware/automotive/vehicle/VehicleProperty.h | head -3

# [8] Set the log tag in the service entry point and build the VSS service
sed -i 's/#define LOG_TAG "VssVhal"/#undef LOG_TAG\n#define LOG_TAG "VssVhal"/' \
    hardware/interfaces/automotive/vehicle/aidl/impl/vss/VssVehicleService.cpp
m android.hardware.automotive.vehicle@V3-vss-service

m android.hardware.automotive.vehicle-V3-ndk

# [9] Full build
m -j$(nproc)
m -j$(nproc) initbootimage bootimage
m -j$(nproc) vendorimage vbmetaimage superimage

# Offline verify binary is in the image
simg2img $ANDROID_PRODUCT_OUT/super.img /tmp/super.raw
rm -rf /tmp/sc && mkdir -p /tmp/sc
lpunpack --partition=vendor_a /tmp/super.raw /tmp/sc/
grep -a -c 'vehicle@V3-vss-service'    /tmp/sc/vendor_a.img   # must be > 0
grep -a -c 'vehicle@V3-emulator-service' /tmp/sc/vendor_a.img # should be 0
```

> **What `apply_aosp14_fixes.sh` does (all idempotent):**
> 1. `[1]` Copy custom `VehicleProperty*.aidl` → `aidl/` (`VehicleProperty.aidl` itself belongs in `aidl_property/`)
> 2. `[2]` Merge custom properties into `aidl_property/VehicleProperty.aidl`, copy to `current/` and `3/`, recompute `.hash` for frozen version 3
> 3. `[3]` Copy C++, headers, and VssGlueAgent artifacts → `aidl/impl/vss/`
> 4. `[4]` Copy SELinux `.te` policies and `file_contexts` labels
> 5. `[5]` AOSP build configuration: remove the default `vintf_fragments`, add FCM exclude, set `aidl/Android.bp` `frozen: true`
> 6. `[6]` Generate `VssProperties.json` runtime config
> 7. `[7]` Inject `LOCAL_VHAL_PRODUCT_PACKAGE` in Cuttlefish device tree

### SELinux policy — where it lives and what it needs

The service runs in one SELinux domain, `hal_vehicle_vss`. `VssGlueAgent` writes its policy,
`vehicle_hal_vss.te`, from a fixed template and adds the `allow` rules of the generated
`vehicle_hal_{domain}.te` files. `apply_aosp14_fixes.sh` (Step 6, [4]) copies the `.te` files to
`system/sepolicy/vendor/` and adds the labels to `file_contexts` in the same directory.

**Template part of `vehicle_hal_vss.te`:**

```
type hal_vehicle_vss, domain;
type hal_vehicle_vss_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(hal_vehicle_vss)
hal_server_domain(hal_vehicle_vss, hal_vehicle)
binder_use(hal_vehicle_vss)
binder_call(hal_vehicle_vss, system_server)
binder_call(system_server, hal_vehicle_vss)
allow hal_vehicle_vss vndbinder_device:chr_file { read write open };
allow hal_vehicle_vss self:process { fork sigchld };
allow hal_vehicle_vss vendor_configs_file:dir search;
allow hal_vehicle_vss vendor_configs_file:file { read getattr open };

# Simulated hardware register files — every domain's C++ implementation
# performs real file I/O under /data/vendor/vss_hw/{domain}/ instead of
# stubbing getValues/setValues, so this type is required unconditionally.
type vss_hw_data_file, file_type, data_file_type;
allow hal_vehicle_vss vss_hw_data_file:dir { search add_name write create };
allow hal_vehicle_vss vss_hw_data_file:file { create read write open getattr unlink };
```

**Labels added to `file_contexts`:**

```
/vendor/bin/hw/android\.hardware\.automotive\.vehicle@V3-vss-service u:object_r:hal_vehicle_vss_exec:s0
/data/vendor/vss_hw(/.*)?    u:object_r:vss_hw_data_file:s0
```

**Verifying the label took effect (after boot):**

```bash
adb root
adb shell ps -AZ | grep vss-service
# expect context: u:r:hal_vehicle_vss:s0  → init_daemon_domain transition worked
adb shell dmesg | grep -i 'avc.*denied' | grep -i hal_vehicle_vss
# no denials for hal_vehicle_vss expected
```

If the process shows a different domain (e.g. `vendor_file`-derived), the `file_contexts`
regex did not match the binary name — check the `@V3-vss-service` literal and the escaped
dots.

### Step 7 — Launch Cuttlefish and Verify Base Image

```bash
cd ~/aosp-14-auto
source build/envsetup.sh
lunch aosp_cf_x86_64_auto-trunk_staging-userdebug

# Kill CVD
pkill -9 -f crosvm 2>/dev/null || true
pkill -9 -f run_cvd 2>/dev/null || true

rm -rf ~/cuttlefish_runtime ~/.cache/cuttlefish /tmp/1001 /tmp/cvd /tmp/*cuttlefi
mkdir -p /tmp/1001/cvd_1/cuttlefish/assembly /tmp/1001/cvd_1/cuttlefish/instances

ls -lh ~/cuttlefish/instances/cvd-1/*.img

launch_cvd --noresume \
    --cpus=8 --memory_mb=8192 \
    --gpu_mode=guest_swiftshader 
```

```bash
# In a new terminal
cd ~/aosp-14-auto && source build/envsetup.sh && lunch aosp_cf_x86_64_auto-trunk_staging-userdebug

adb devices
# Expected: 0.0.0.0:6520  device
adb -s 0.0.0.0:6520 wait-for-device && echo "✓ ready"
adb root
adb shell vdc checkpoint commitChanges
adb remount
adb sync

# NDK part
adb push out/target/product/vsoc_x86_64_only/system/lib64/android.hardware.automotive.vehicle-V3-ndk.so /system/lib64/
# Service binary
adb push out/target/product/vsoc_x86_64_only/vendor/bin/hw/android.hardware.automotive.vehicle@V3-vss-service /vendor/bin/hw/

adb reboot
adb -s 0.0.0.0:6520 wait-for-device && echo "✓ ready"

adb root
adb shell stop vendor.vehicle-hal-vss
adb shell start vendor.vehicle-hal-vss
sleep 5

# Verify the service
adb shell logcat -d | grep -i "vss-service\|V3-vss" | tail -10
adb -s 0.0.0.0:6520 shell cmd car_service get-vhal-backend
# Expected: Vehicle HAL backend: AIDL

adb -s 0.0.0.0:6520 shell getenforce
# Expected: Enforcing

# List all available properties with their IDs
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default

# INT READ_WRITE — expected: SET OK, then value: 3
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default --set VEHICLE_CHILDREN_POWEROPTIMIZELEVEL -i 3
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default --get VEHICLE_CHILDREN_POWEROPTIMIZELEVEL

# BOOLEAN READ_WRITE — expected: SET OK, then value: 1
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default --set VEHICLE_CHILDREN_ADAS_CHILDREN_EBA_CHILDREN_ISENABLED -i 1
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default --get VEHICLE_CHILDREN_ADAS_CHILDREN_EBA_CHILDREN_ISENABLED

rm -fr ./test_200_signals.sh
curl -O https://raw.githubusercontent.com/appdev1307/code-codegen-aosp-llm-based/main/test_200_signals.sh
chmod +x ./test_200_signals.sh

```

### Step 8 — Build VTS, Deploy VssVehicleHardware, Run Tests

VssVehicleHardware is built into the full image (Step 6).
This step builds the VTS test, deploys on Cuttlefish, and runs validation.

#### 8a — Build VTS Test (C5 output)

```bash
# Copy the VTS tests (C5 output) into the AOSP tree
rm -rf test/vts/vss_vehicle
mkdir -p test/vts/vss_vehicle
cp ~/output_c5/vts/VtsHalAutomotiveVehicleVss.cpp \
   ~/output_c5/vts/VtsHalAutomotiveVehicleVss.xml \
   ~/output_c5/vts/Android.bp \
   test/vts/vss_vehicle/

# Ensure NDK version matches (V3 for AOSP 14)
grep "automotive.vehicle-V" test/vts/vss_vehicle/Android.bp
sed -i 's/automotive.vehicle-V[0-9]*-ndk/automotive.vehicle-V3-ndk/' \
    test/vts/vss_vehicle/Android.bp

sed -i '/android.hardware.automotive.vehicle-V3-ndk/a\        "android.hardware.automotive.vehicle.property-V3-ndk",' \
    test/vts/vss_vehicle/Android.bp
grep -A5 "shared_libs" test/vts/vss_vehicle/Android.bp


# Build VTS
mmm test/vts/vss_vehicle 

# Verify binary built
find out/target/product/vsoc_x86_64_only -name "VtsHalAutomotiveVehicleVss" 2>/dev/null

# Sync the device if the test binary is missing
adb root 
adb remount
adb sync   
```

#### 8b — Deploy VssVehicleHardware on Cuttlefish

Step 7 — Launch Cuttlefish and Verify Base Image

#### 8c — Run VTS

```bash
# Run all 7 VTS tests
atest VtsHalAutomotiveVehicleVss -- --serial 0.0.0.0:6520

# Recorded result: 6/7 PASSED
# [1/7] ServiceAvailable         : PASSED
# [2/7] VssPropertiesRegistered  : PASSED  (500 props)
# [3/7] AllIdsUnique             : PASSED
# [4/7] AllIdsWellFormed         : PASSED
# [5/7] VssPropertiesReadable    : PASSED
# [6/7] VssPropertiesWritable    : PASSED
# [7/7] VssPropertyRoundTrip     : FAILED  (499/500 props persisted, 0x21203064 failed)
```

### Step 9 — Clean Up

```bash
# Delete VM (stops all billing)
gcloud compute instances delete aosp-builder-cutterfish --zone=us-central1-a

# Delete GCS bucket
gsutil rm -r gs://aosp-thesis-temp 2>/dev/null

# Stop VM without deleting (pauses compute, ~$0.10/day for disk)
gcloud compute instances stop aosp-builder-cutterfish --zone=us-central1-a
gcloud compute instances start aosp-builder-cutterfish --zone=us-central1-a
```

---

## Project Structure

```
code-codegen-aosp-llm-based/
├── multi_main.py                  # C1: Baseline pipeline
├── multi_main_adaptive.py         # C2: Adaptive pipeline
├── multi_main_rag_dspy.py         # C3: RAG+DSPy pipeline
├── multi_main_c4_feedback.py      # C4: Feedback loop pipeline
├── multi_main_c5.py               # C5: integration, generates the VTS tests from the C4 output
├── agents/
│   ├── rag_dspy_mixin.py          # RAG+DSPy shared logic
│   ├── rag_dspy_architect_agent.py
│   ├── rag_dspy_aidl_agent.py     # 32-bit AAOS ID encoding, chunked generation (CHUNK_SIZE=60)
│   ├── rag_dspy_cpp_agent.py      # Chunked generation (CHUNK_SIZE=30)
│   │                              # CppSkeletonSignature + CppPropertyEntriesSignature
│   ├── vss_glue_agent.py          # Generates VssVehicleHardware + Android.bp + SELinux + manifest
│   │                              # Uses unified VehicleProperty.h (not per-domain headers)
│   ├── rag_dspy_selinux_agent.py
│   ├── rag_dspy_backend_agent.py
│   └── ...
├── dspy_opt/
│   ├── optimizer.py               # MIPROv2 runner (requires optuna)
│   ├── hal_signatures.py          # DSPy Signatures — CppSkeletonSignature,
│   │                              # CppPropertyEntriesSignature, CppVehicleAssertions
│   ├── metrics.py
│   ├── validators.py              # validate_cpp() with include-path resolution,
│   │                              # _reorder_class_decl_first, _build_aidl_enum_stub
│   └── saved/                     # Optimised programs
├── rag/
│   ├── aosp_indexer.py            # AOSP → ChromaDB (HIDL excluded by path)
│   ├── aosp_retriever.py          # Hybrid retrieval: dense + BM25 + reranker
│   └── chroma_db/                 # 7 collections (24,245 chunks)
├── dataset/
│   └── vss.json                   # Vehicle Signal Specification (1571 signals)
├── aosp_source/                   # AOSP shallow clones for RAG indexing
├── experiments/results/
├── apply_aosp14_fixes.sh          # Full AOSP integration: copy + merge + hash + SELinux + VHAL swap
├── merge_vehicle_property.py      # Standalone: merge custom enums into aidl_property/VehicleProperty.aidl
├── apply_chroma_fix.py            # ChromaDB client setup
├── output/                        # C1 output
├── output_adaptive/               # C2 output
├── output_rag_dspy/               # C3 output
├── output_c4_feedback/            # C4 output
└── output_c5/vts/                 # C5 output: VTS tests
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).