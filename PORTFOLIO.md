# Turn your finished labs into a portfolio

A certificate says you passed an exam. A portfolio shows the networks you built and the faults you fixed. This guide
turns the labs you finish in the [course](course/README.md) into a public GitHub repository you can link from your CV
and your LinkedIn profile.

## 1. Create the repository

1. Sign in to GitHub and create a new public repository, for example `ccna-labs`.
2. Tick "Add a README file".
3. Add a copy of [PROGRESS.md](PROGRESS.md) to it, so anyone can see how far you are.

## 2. Add a folder per lab you finish

Name each folder after the lab, for example `lab-11-trunks-802-1q-native-vlan/`, and put three things in it:

- **Your own file.** Save the start file under a new name once you have done the tasks (`my-solution.pkt`). Your own
  work, never the solution file from this repository.
- **A screenshot or two.** The topology, and the output that proves it works: `show interfaces trunk`, a successful
  ping, a full OSPF neighbor table.
- **A short README.md** in your own words. Use the template below.

## 3. The lab README template

Copy this into each lab folder and fill it in:

```markdown
# Trunks: 802.1Q, allowed VLANs and the native VLAN

Your topology screenshot goes here.

## What I built
Two switches joined by an 802.1Q trunk carrying VLANs 10 and 20, with VLAN 99 as the native VLAN.

## How I checked it
- `show interfaces trunk`: both ends trunking, native VLAN 99, VLANs 10 and 20 allowed
- PC1 in VLAN 10 pings PC3 in VLAN 10 across the trunk

## The faults I found in the broken file
1. Native VLAN mismatch: SW1 used 1, SW2 used 99. Found it in the CDP log message. Fixed with `switchport trunk native vlan 99`.
2. VLAN 20 missing from the allowed list. Found it with `show interfaces trunk`. Fixed with `switchport trunk allowed vlan add 20`.

## What I would do differently in production
Prune the trunk to only the VLANs it needs and move the native VLAN off VLAN 1.
```

The fault write-ups are the part people read. Anyone can follow a lab, but explaining how you found a fault shows how
you think.

## 4. Make the front page

Your repository's own README.md is the first thing a visitor sees. Keep it short:

- One line on who you are and what you are working towards (the CCNA, a first network job).
- A table of your labs: number, name, what it shows, a link to the folder.
- The two or three labs you are proudest of at the top, usually the project builds.

## 5. Show it

- Pin the repository on your GitHub profile (Customize your pins on your profile page).
- Add the link to your CV under a "Labs" or "Projects" heading.
- Add it to the Featured section of your LinkedIn profile.
- Share a lab you are proud of in the [study group](https://github.com/netpilot-labs/ccna-packet-tracer-labs/discussions), in Show and tell.

## Good habits

- Commit after every lab, with a message that says what you did ("Lab 25: OSPF point-to-point, all neighbors Full").
  A steady history shows steady work.
- Never put real passwords, keys or a real company's addresses in a public repository.
- Redo a lab from the start file a month later and update your write-up: you will spot what you missed.
