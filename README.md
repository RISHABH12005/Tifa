# Tifa

A rigged 3D model of Tifa Lockhart from *Final Fantasy VII*. It includes textures and body and hair animation, with idle breathing, a soft settle, and a subtle smile.

## GitHub commands

Install Git LFS and make sure your GitHub account has access to this private repo. On the first download:

```bash
git lfs install
git clone https://github.com/RISHABH12005/Tifa.git
cd Tifa
```

To pull updates from `main`, run these commands inside the cloned `Tifa` folder:

```bash
git pull --ff-only origin main
git lfs pull
```

To push model changes from your local `main` branch with write access:

```bash
git status
git add -- Model/
git diff --cached --stat
git commit -m "Update Tifa model"
git push origin main
```

## Simplify settings

In **Render Properties → Simplify**, set **Max Subdivision** from **3** to **0** for both **Viewport** and **Render**.
