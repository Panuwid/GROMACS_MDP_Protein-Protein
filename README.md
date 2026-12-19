# CHARMM36m MD Protocol

GROMACS parameter files for simulating a protein–protein complex
(vaccine construct + receptor) in water.

**Force field:** CHARMM36m · **Water:** TIP3P · **Temperature:** 310 K · **Production:** 200 ns

---

## What each file does

| File | What it does | Takes |
|---|---|---|
| `ions.mdp` | Not a real run. `genion` needs a `.tpr` file to know where to put the salt — this makes it. | seconds |
| `em.mdp` | Pushes apart atoms that overlap after adding water. Nothing moves in time yet. | minutes |
| `nvt.mdp` | Heats the water to 310 K while the protein is held still with springs. | 500 ps |
| `npt.mdp` | Lets the box shrink to the right water density. Protein still held still. | 1 ns |
| `md.mdp` | Springs off, everything free. **This is the data you analyse.** | 200 ns |

The idea is to **let go one step at a time**. Fix the clashes, then warm it up,
then set the density, then release. Skip a step and the two chains usually
drift apart in the first 100 ps.

---

## Run them in this order

```bash
# topology, box, water, salt
gmx pdb2gmx  -f complex.pdb -o proc.gro -p topol.top -ff charmm36m -water tip3p -ignh -ter
gmx editconf -f proc.gro -o box.gro -c -d 1.2 -bt dodecahedron
gmx solvate  -cp box.gro -cs spc216.gro -o solv.gro -p topol.top
gmx grompp   -f ions.mdp -c solv.gro -p topol.top -o ions.tpr
echo SOL | gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname NA -nname CL -neutral -conc 0.15

# the four real stages
gmx grompp -f em.mdp  -c solv_ions.gro                 -p topol.top -o em.tpr  && gmx mdrun -deffnm em
gmx grompp -f nvt.mdp -c em.gro  -r em.gro             -p topol.top -o nvt.tpr && gmx mdrun -deffnm nvt
gmx grompp -f npt.mdp -c nvt.gro -r nvt.gro -t nvt.cpt -p topol.top -o npt.tpr && gmx mdrun -deffnm npt
gmx grompp -f md.mdp  -c npt.gro            -t npt.cpt -p topol.top -o md.tpr  && gmx mdrun -deffnm md
```

---

## Why the cutoffs look unusual

CHARMM36m eases the van der Waals force smoothly to zero between 1.0 and
1.2 nm. Chopping it off in one step gives every atom pair a small kick as it
crosses the cutoff, and the system slowly heats itself up.

This is why `rvdw = 1.2` and `vdw-modifier = force-switch`. AMBER tutorials use
1.0 nm and `potential-shift` — **those numbers are not interchangeable.**

---

## Three things people get wrong

1. **CHARMM36m is not included with GROMACS.** Download `charmm36-<date>.ff`
   from the MacKerell lab and unpack it here before running `pdb2gmx`.
2. **`-r` is required** for `nvt` and `npt`, because those two files use
   position restraints.
3. **`md.mdp` must have `define` commented out.** If restraints are left on,
   your 200 ns gives a beautifully flat RMSD — because the protein could not
   move.

---

## Before you trust the run

- After **EM** — `Fmax` under 1000, potential energy negative and steady
- After **NVT** — temperature flat at 310 ± 2 K
- After **NPT** — density flat around 1000 kg/m³

Then run production three times with different `gen-seed` values.
