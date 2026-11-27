# 2. Set up Linux and Windows GPU servers

The following is a clean-room Azure example. Replace example names with your own. It does not recreate any private project's network or identities. Use the Azure portal or CLI as appropriate. Provisioning incurs charges; review the selected resources before creating them.

## A. Plan the machine sizes

| Example | vCPU | RAM | GPU | Suggested managed OS disk |
| --- | ---: | ---: | --- | ---: |
| Standard_NC4as_T4_v3, Linux | 4 | 28 GiB | 1 NVIDIA T4, 16 GiB VRAM | 320 GiB |
| Standard_NC8as_T4_v3, Windows | 8 | 56 GiB | 1 NVIDIA T4, 16 GiB VRAM | 320 GiB |

These are examples used in the game-development pattern, not universal minimums. See [T4 specifications](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ncast4v3-series) and [graphics-oriented NVads A10 v5 sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/nva10v5-series) for alternatives. Fractional GPUs have less VRAM than a whole GPU. Use a separate data disk if the game or cache outgrows the OS disk; temporary disks can be lost.

For four of each example machine, request at least 48 vCPUs in the family and sufficient total regional quota (4 x 4 + 4 x 8). Check actual availability; quota is not a capacity reservation. See [quota requests](https://learn.microsoft.com/en-us/azure/quotas/per-vm-quota-requests).

~~~bash
az login
az account show --query "{name:name}" -o table
REGION=eastus # example only; select a region with capacity
az vm list-usage --location "$REGION" -o table
az vm list-skus --location "$REGION" --resource-type virtualMachines --size Standard_NC --all -o table
~~~

## B. Create networking and two pilot VMs

In the Azure portal, create a dedicated resource group, virtual network and subnet for development. Create a network security group with no unrestricted inbound SSH, RDP, game, dev-server or debugger ports. Prefer private IPs with VPN or Azure Bastion; grant SSH/RDP only from approved access paths. For private-only machines, configure outbound access (for example a NAT gateway with an egress policy) for Git and dependencies.

Create the first Linux VM using a supported Ubuntu image and the Linux size from the table. Choose SSH public-key authentication, no public IP, a 320 GiB persistent managed disk, and the development subnet. Create the first Windows VM using a supported Windows Server image or appropriate licensed client image and the Windows size. Supply its admin credential securely through the portal, never through a checked-in file or shell history. Connect via a secure management path. Use a non-admin worker account for normal tasks.

CLI example for the Linux pilot after the resource group, VNet/subnet and restricted network policy exist:

~~~bash
RG=game-dev-example
VNET=game-dev-vnet
SUBNET=workers
NSG=game-dev-worker-nsg
az vm create --resource-group "$RG" --name linux-gpu-01 \
  --location "$REGION" --image Ubuntu2204 \
  --size Standard_NC4as_T4_v3 --os-disk-size-gb 320 \
  --storage-sku StandardSSD_LRS --admin-username gameworker \
  --ssh-key-values "$HOME/.ssh/game-workers.pub" \
  --vnet-name "$VNET" --subnet "$SUBNET" --nsg "$NSG" \
  --public-ip-address "" --nsg-rule NONE
~~~

Generate the SSH key locally first if needed. Retain private keys on their authorized devices. Make sure the referenced image and size are available and compatible with your security policy. Use Azure's image catalog rather than assuming a particular image alias exists.

## C. Install graphics drivers and development tools

On both machines, select the driver that supports the graphics workload, not just CUDA compute. Microsoft documents [Linux NVIDIA drivers](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/n-series-driver-setup) and [Windows NVIDIA drivers](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/n-series-driver-setup). For NCasT4_v3 graphics, follow the applicable GRID/RTX virtual workstation instructions and verify licensing. Do not assume the default extension installs the correct graphics driver. Keep Secure Boot where supported; follow vendor signed-module guidance. Reboot after driver installation as needed.

Linux: install Git, Git LFS, your pinned language/toolchain versions, Blender if used, the engine and test dependencies. For a web/Electron game, install your project's Node version, package manager and Playwright browsers. For real rendering, configure a GPU-backed Xorg/desktop or supported EGL/Vulkan path. Xvfb alone is not proof of GPU acceleration.

Windows: install the same Git/LFS and game toolchain, engine SDKs, and supported graphics drivers. Enable [Windows OpenSSH Server](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse) if using SSH. Use a controlled interactive desktop session for graphical QA; a service or SSH session may not have access to the same graphics/display context. Do not leave unattended privileged desktops logged in. Keep user test profiles separate.

On both, run:

~~~text
nvidia-smi
git --version
git lfs version
~~~

On Linux, validate graphics with glxinfo -B (when an X display is configured) and vulkaninfo --summary for Vulkan. On Windows run dxdiag and inspect the engine/Chromium GPU report. These commands depend on installed tools. Check GPU renderer name, VRAM, hardware acceleration, driver version, display resolution, and a real game frame. A successful nvidia-smi only proves driver/device visibility, not that your game uses it.

## D. Connect the coordinator

Over the private network, add SSH aliases on the coordinator using verified host keys:

~~~sshconfig
Host game-linux-01
  HostName linux-worker.example.invalid
  User gameworker
  IdentityFile ~/.ssh/game-workers
  IdentitiesOnly yes
  StrictHostKeyChecking yes

Host game-win-01
  HostName windows-worker.example.invalid
  User gameworker
  IdentityFile ~/.ssh/game-workers
  IdentitiesOnly yes
  StrictHostKeyChecking yes
~~~

The .invalid domains are deliberate placeholders. Replace them with private DNS names or approved reachable addresses. Verify host fingerprints out of band before first use. Then run ssh game-linux-01 nvidia-smi and ssh game-win-01 nvidia-smi. For Windows shell commands, choose PowerShell explicitly when appropriate.

For a Vite dev server, bind on the worker's loopback interface (127.0.0.1), then connect locally using a tunnel:

~~~bash
ssh -N -L 15310:127.0.0.1:5310 game-linux-01
~~~

Open http://127.0.0.1:15310 locally. Browser rendering on the coordinator is **not** a remote GPU test: launch the browser/game on the worker for GPU measurements and capture there.

## E. Set up Git on each worker

Use a repository-scoped read-only key for QA/build checkouts. Use separate GitHub App credentials with short-lived tokens, or distinct repo-scoped write deploy keys only on editing workers that require pushes. Never reuse personal GitHub tokens or the SSH admin key. See [GitHub deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys). Protect main and restrict release credentials.

Create a read-only build cache and, if the worker edits code, a separate editable clone. Clone your own game repository after credentials are configured. Set Git author identity for traceability and install Git LFS. Fetch LFS assets required by the scenario; verify actual files rather than pointer text. For read-only QA checkouts, fetch and check out a specific commit in detached mode. Never run destructive Git cleanup in an editable or shared checkout.

Verify read access via git ls-remote origin HEAD. To test approved write access, push a disposable branch in the intended repository (not main), verify it remotely and delete only your test branch if permitted. A successful fetch is not proof of write access.

## F. Validate, clone, and operate

1. Build one game revision on Linux and Windows and run a real headed smoke test.
2. Version the known-good toolchain and create an Azure Compute Gallery image or another reproducible provisioning recipe. Generalize images according to OS guidance; never capture credentials, host keys, tokens, personal profiles, or private game state.
3. Provision additional machines from that recipe, assign unique identities, verify host keys/drivers, and register each in a private copy of the fleet inventory.
4. Check free space inside the guest, not just managed-disk size. If resizing, extend the partition/filesystem as required. Keep a documented minimum free-space threshold.
5. Before running a campaign, verify each worker's connectivity, renderer, source revision, available disk, license status and current reservations. After kernel updates, recheck GPU driver modules.

When a machine is idle, drain and verify its jobs have finished before running az vm deallocate -g "$RG" -n linux-gpu-01. To bring it back, use az vm start -g "$RG" -n linux-gpu-01. Persistent disk/network charges and quotas may remain. Never automate deletion of resources outside the dedicated development group.
