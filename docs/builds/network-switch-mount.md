# 🔧 Build: network switch inside the NAS case

**Status:** 🟡 Designed in 3D, not installed yet

The plan is to mount a small managed switch in the empty top 5.25" drive bay, so the NAS and its network gear live in one tidy box. It also gives the lab a switch that supports VLANs and port mirroring.

## 🧰 Parts

| Part | Detail |
|---|---|
| Switch | TP-Link TL-SG105E: 5-port gigabit, managed, about 100 × 98 × 25 mm |
| Mount | 5.25" to 3.5" bay adapter with a **flat metal floor**. Side-rail kits give the switch nothing to sit on |
| Fixing | Hook-and-loop strap, plus four M3 × 5 mm screws |
| Cabling | Cat6 patch leads, reusable cable ties and labels |

## 📐 Design

```
 front of case                                 rear of case
┌───────────────────────────┐
│ top 5.25" bay             │
│  ┌─────────────────┐      │
│  │ switch    ports ├──────┼── Cat6 ──► rear grommets ──► router / NAS
│  └─────────────────┘      │
│  flat tray, strapped down │
└───────────────────────────┘
```

| Dimension | Value |
|---|---|
| Bay (inside) | about 146 mm wide × 41 mm tall |
| Tray, as modelled | 150 × 145.6 × 25 mm |
| Space around the switch | about 19 mm above and 23 mm each side |

The case dimensions were estimated from photos, so the bay needs measuring before buying the adapter. In the 3D model the tray slides in from inside the case without hitting the motherboard or cards.

## 🧠 Decisions

- **Ports face inwards**, so cables run along the top edge and out through the rear grommets.
- **The switch has its own power adapter**, not a feed from the PC's power supply. The network stays up when the NAS is off.
- **Bought adapter instead of a 3D-printed tray.** It's metal, and standard drive screws fit it. The 3D model is for checking the fit first.

## ✅ Build checklist

- [x] Choose the switch
- [x] Model the case, tray and switch in 3D and check the fit
- [ ] Measure the bay and check a network plug fits through a grommet
- [ ] Buy the adapter and test the switch on the desk
- [ ] Shut down cleanly, fit the tray and run the cables
- [ ] Check every drive is detected before starting the array
- [ ] Change the switch's default password
- [ ] Set up VLANs (also needs a router that supports them)
