# 🎮 mango-gaming-apt

A custom APT repository of gaming and graphics performance tweaks
for Ubuntu 20.04+ (ARM64), maintained by **TheMangoDeveloper**.
Companion to `mango-gaming_termux_arch` (the Arch/pacman version) —
same tweaks, packaged as a `.deb` for Ubuntu instead.

---

## 📦 For users — add the repo

```bash
echo "deb [trusted=yes arch=arm64] https://themangodeveloper-eng.github.io/mango-gaming-apt/repo stable main" | sudo tee /etc/apt/sources.list.d/mango-gaming.list

sudo apt update
sudo apt install mangogaming-tweaks
```

> ⚠️ `[trusted=yes]` skips GPG signature verification since packages
> aren't signed yet — only add this repo if you trust the source.
> See "Signing packages" below for a safer setup later.

---

## 🧩 Packages

| Package | Description |
|---|---|
| `mangogaming-tweaks` | `mango-play` launcher wrapper (gamemode + mangohud) + sysctl performance tuning |

---

## 🛠️ For maintainers — build the repo

### 1. Get a working Ubuntu environment

Either real Ubuntu 20.04+, or inside Termux:

```bash
pkg install proot-distro -y
proot-distro install ubuntu
proot-distro login ubuntu
```

### 2. Install build tools

```bash
apt update
apt install dpkg-dev apt-utils -y
```

### 3. Get the repo files onto the device

```bash
git clone https://github.com/themangodeveloper-eng/mango-gaming-apt.git
cd mango-gaming-apt
```

### 4. Build

```bash
chmod +x build-repo.sh
./build-repo.sh
```

This builds `mangogaming-tweaks_1.0.0_arm64.deb`, drops it into
`repo/pool/main/`, and generates the `Packages`/`Packages.gz` index
and `Release` file APT needs under `repo/dists/stable/`.

### 5. Publish

```bash
git add repo/
git commit -m "Build ARM64 packages"
git push
```

With GitHub Pages enabled on this repo, `repo/` becomes reachable at
the URL used in the `sources.list.d` line above.

---

## ➕ Adding a new package

1. `mkdir package/your-package-name` with the same `DEBIAN/control`,
   `DEBIAN/postinst` (optional), and file layout (`usr/bin/...`, etc.)
2. Update `build-repo.sh` to also `dpkg-deb --build` that folder
3. Run `./build-repo.sh` again

---

## 🔐 Signing packages (recommended before wider distribution)

```bash
gpg --full-generate-key
apt-ftparchive release repo/dists/stable > repo/dists/stable/Release
gpg --default-key YOUR_KEY_ID -abs -o repo/dists/stable/Release.gpg repo/dists/stable/Release
gpg --default-key YOUR_KEY_ID --clearsign -o repo/dists/stable/InRelease repo/dists/stable/Release
```

Then remove `[trusted=yes]` from the `sources.list.d` line and have
users import your public key instead:

```bash
curl -fsSL https://themangodeveloper-eng.github.io/mango-gaming-apt/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/mango-gaming.gpg
```

---

## 📄 License

GPLv3
