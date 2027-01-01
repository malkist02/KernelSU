## *KernelSU*

<img src="https://kernelsu.org/logo.png" style="width: 96px;" alt="logo"> A kernel-based root solution for Android devices.

---

## 🔧 KernelSU Integration (Recommended)

This project uses an enhanced integration method based on
[Backslashxx/KernelSU](https://github.com/backslashxx/KernelSU).

## 🚀 Quick Setup

Run this inside your kernel source:

```sh
curl -LSs "https://raw.githubusercontent.com/malkist02/KernelSU/refs/heads/main/kernel/setup.sh" | bash -s main
```

This will automatically integrate KernelSU using the syscall method.

---

✅ Supported multi Manager
Just choose one, whichever one you like
Don't use spoofed version

- [KSU Official](https://t.me/KernelSU_group/3234)
- [KernelSU-Next](https://t.me/ksunext_ci)
- [xxKSU](https://github.com/MasMasBertelur/KernelSU/releases)
- [BakaSU](https://t.me/BakaSU_Grp/4)
- [FinaSU](https://t.me/FinaSU)
- [SukiSU](https://t.me/Sukiksu/7114)
---

## ⚙️ Requirements

Before building your kernel:

- Remove all hook implementations (to avoid conflicts)

- Enable:
```config
CONFIG_KSU=y
CONFIG_KSU_TAMPER_SYSCALL_TABLE=y
```

or if you want use BRANCH_LINK

```config
CONFIG_KSU=y
# CONFIG_KSU_TAMPER_SYSCALL_TABLE is not set
CONFIG_KSU_HACK_ARM64_BRANCH_LINK=y
```

- Disable:
```config
# CONFIG_KPROBES is not set
```

- Implant latest SusFS to your kernel source (opsional)

```config
CONFIG_KSU_SUSFS=y
```

---

## 📝 Integration Notes

- Recommended to use a clean kernel source
- Do not mix with other hooking methods
- Always perform a full rebuild after changing configs
