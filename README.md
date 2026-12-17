## Gorilla Unleashed

Software for people with old hardware, slow connections and no credit card.

Every project here targets the same machine: a laptop someone else threw away,
on a line measured in single-digit KB/s. Download size is somebody's afternoon.
Tokens are a bill they cannot pay. Free and no-account paths come first — not as
a fallback, as the default.

Everything is documented in **two tracks**: a complete plain-language
explanation for people who cannot read the code, and a developer record precise
enough to rebuild from. Claims are marked *measured* or *inferred*, because
"transparent in theory, closed door in practice" is the failure all of this
exists to avoid.

---

### 🐧 Kernel

| | |
|---|---|
| **[debian-kernel](https://github.com/gorillanobakaa-dot/debian-kernel)** | Every Gorilla kernel in one place — 7.1.2, 7.0.9, 7.0.5, 6.19.13. Patches, configs, one-click builders, prebuilt `.deb` packages. Tuned audio/Wi-Fi coexistence, BBR + FQ-CoDel. |

### 🌐 Browsers

| | |
|---|---|
| **[firefox-154](https://github.com/gorillanobakaa-dot/firefox-154)** | Telemetry-stripped, hardware-accelerated Firefox 154 for low-end laptops. Patch set, one-command builder, dual-track docs. |

### 🤖 Agent

| | |
|---|---|
| **[Gorilla.Opencode](https://github.com/gorillanobakaa-dot/Gorilla.Opencode)** | A terminal AI coding agent, revived from the archived original and taken somewhere else entirely: all-source intelligence research with graded sources, per-turn cost transparency, session recovery and storage control. 860 tests where upstream had 10. |

### 🔧 Tools

| | |
|---|---|
| **[pfind](https://github.com/gorillanobakaa-dot/pfind)** | Hybrid file and code search — ripgrep speed with semantic recall, reciprocal-rank fused. Single file, no daemon. |
| **[searchfox-tools](https://github.com/gorillanobakaa-dot/searchfox-tools)** | Structured code intelligence against Mozilla's Searchfox, including blast-radius analysis. |
| **[dual-track-doc-generator](https://github.com/gorillanobakaa-dot/dual-track-doc-generator)** | The generator behind the two-track documentation used across these projects. |
| **[sensors-gorilla](https://github.com/gorillanobakaa-dot/sensors-gorilla)** | Hardware monitoring that reads plainly on a laptop with no fan curve to speak of. |
| **[model-eval](https://github.com/gorillanobakaa-dot/model-eval)** | Benchmarking LLMs on what they actually cost you. |
| **[black-gorilla-theme](https://github.com/gorillanobakaa-dot/black-gorilla-theme)** | A dark GTK/GNOME theme. |

### 🩹 Fixes for hardware nobody supports any more

| | |
|---|---|
| **[apple-superdrive-enabler](https://github.com/gorillanobakaa-dot/apple-superdrive-enabler)** | Makes an Apple USB SuperDrive work on a non-Apple Linux machine. |
| **[speaker-loudness-fix](https://github.com/gorillanobakaa-dot/speaker-loudness-fix)** | Restores usable volume on laptops whose speakers were left quiet by the driver. |

### 📖 Writing

| | |
|---|---|
| **[respect-your-llms](https://github.com/gorillanobakaa-dot/respect-your-llms)** | On working with language models without being taken for a ride. |

---

*Everything here runs on a 2012 laptop with 16 GB of RAM and integrated
graphics, because that is the machine it is built on.*

### The machine we build for

Gorilla software is built for people with old hardware and little money: a kid in Africa, a pensioner, anyone with no
credit card and data sold by the megabyte.

Their computer is a budget laptop from about 2010 (we design for laptops: if it runs on a laptop of that era, it runs
on a desktop of that era). A typical one: a 15.6-inch Acer, Toshiba or Dell, Core i3 or Celeron, 2 to 4 GB, 5,400 rpm
disk, Windows 7. It is still the reality on the ground in many places today.

| | Normal | Top of the range (rare) |
|---|---|---|
| Processor | Celeron, Pentium or first-generation Core i3: 2 cores, about 1.5 to 2.5 GHz, no AVX2 | Core i3 |
| RAM | 2 to 4 GB | 8 GB (already a luxury) |
| Disk | spinning hard disk, 5,400 rpm, 250 to 500 GB, nearly full | 7,200 rpm hard disk. No SSD, no NVMe |
| Graphics | built into the processor (Intel GMA or HD) | a small separate card |
| Cooling | one small fan, dust inside, dried thermal paste: the processor slows down when hot, then shuts down | a clean fan |
| Battery | worn out: runs only on the charger | a few hours |
| Screen | 1366 x 768 | the same |
| System | Windows 7 or an old Linux, sometimes 32-bit | Windows 10 |
| Network | a few KB/s, paid by the megabyte, often cut | slow broadband |

**The rule: if it cannot run on that whole machine, it is wrong.** The limits come together, never one at a time:
a Celeron, Pentium or sub-i3 processor (2 slow cores, no AVX2) AND 2 to 4 GB AND a 5,400 rpm disk AND one small dusty
fan. "It has 4 GB but an i7" or "4 GB but an SSD" is not our user. Never assume a faster part to make a design fit.
This holds for every tool, hook, loop, background job and build step, in every Gorilla project: past, present and
future.

What this means for the code:

- **Memory:** all background work together fits in 300 MB. One listener per machine, under 50 MB.
- **Processor:** a hook finishes in under 1 second on 2 slow cores and leaves nothing running. No busy loops.
- **Disk:** a spinning disk is slow at many small reads and writes. Read and write few, large files; never rescan a
  whole folder tree on every event.
- **Heat:** a hot laptop slows down, then shuts down. Never keep every core busy for long. Leave room for the fan.
- **Network:** work offline first; send only what is needed, small.

A 64 GB workstation is the developer's machine, not the user's. Something that "works here" has not been tested.
A computer that overheats or runs out of memory ends every long job. Protecting the machine comes before speed.

Sources for the table: budget laptops of 2010 and 2011 (TechSpot buying guide, first half of 2011; Kotaku best
notebooks of 2010).
