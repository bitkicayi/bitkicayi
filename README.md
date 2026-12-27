<img src="assets/cover.svg" width="100%" alt="one must imagine the droid happy. roll back, push again. burak ege, embedded systems, bursa">

<div align="center">
  <p><strong>computer engineering student · embedded systems enthusiast · aspiring low-level engineer</strong></p>
  <p><em>a carbon-based peripheral. safely ejected from an internship, still attached to a breadboard.</em></p>
  <p>
    <a href="https://www.linkedin.com/in/burak-ege-yasar/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"></a>
    <a href="https://github.com/bitkicayi"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  </p>
  <p>
    <img alt="build: passing (allegedly)" src="https://img.shields.io/badge/build-passing%20%28allegedly%29-brightgreen?style=flat-square">
    <img alt="internship: exit code 0" src="https://img.shields.io/badge/internship-exit%20code%200-blue?style=flat-square">
    <img alt="coffee: critically low" src="https://img.shields.io/badge/coffee-critically%20low-6f4e37?style=flat-square">
    <img alt="common ground: not found" src="https://img.shields.io/badge/common%20ground-not%20found-critical?style=flat-square">
    <img alt="sleep: deprecated" src="https://img.shields.io/badge/sleep-deprecated-lightgrey?style=flat-square">
  </p>
</div>

---

### `bitkicayi@bitkicayi:~$ dmesg | grep -i human`

```console
[    0.000000] Booting human v1.0 (bursa technical university, computer engineering)
[    0.000420] coffee: filter coffee detected, brewing at 92°C
[    0.133700] internship0: detached cleanly after 21 weeks, exit code 0. init is surprised
[    1.024000] firmware: c++ loaded, web control panel attached
[    2.718281] uart0: ttyS0 at 115200 baud, rx/tx swapped (again)
[    3.141592] can0: bus-off. six motors silenced by one extra 120 ohm resistor
[    4.000000] mqtt: broker is reconsidering its life choices... timeout
[    6.022140] gnd: common ground not found, everything is floating, including me
[   42.000000] kernel: learning device drivers, tainted by curiosity
[   94.000000] EXT4-fs (nvme0n1p5): 94% full. instead of deleting anything, wrote a therapist
[  404.000000] meaning: not found
```

## 🧠 about me

```text
BURAK-EGE(1)                    User Commands                   BURAK-EGE(1)

NAME
       burak-ege - converts filter coffee into firmware, with losses

SYNOPSIS
       burak-ege [--coffee=filter] [--sleep=optional] [--touch-it-again]

DESCRIPTION
       Computer engineering student at Bursa Technical University.
       Spends most days having existential crises in front of a heap of
       wires, sensors and randomly blinking LEDs, building embedded systems
       that run purely on voltage and stubbornness: Raspberry Pi, STM32,
       ESP32, and other tiny pieces of silicon that question his...
       ...that question everyone's intelligence equally.

       Recently returned from 21 weeks of internship: C++ firmware, a
       robot arm, a robot that refuses to stay down, and a soldering
       iron. An AI assistant confidently generates code; the human
       confidently pretends to understand it, then measures it.

OPTIONS
       --can, --rs485, --uart, --mqtt
              Make devices talk to each other. Agreement not guaranteed.

       --lower-level
              Embedded Linux, device drivers, C and Linux internals.
              Aspiring, not claiming mastery. Progress is slow, the rabbit
              hole is deep, and the kernel does not care about feelings.

       --ccna
              Cisco CCNAv7 ITN certified. Has never once convinced an
              uncooperative MQTT broker to reconsider its life choices.

       --internship
              Deprecated since 25 December 2026. Kept for backward
              compatibility and as a conversation starter.

       --wander
              Backend, networking, and whatever else looks interesting
              at 2 AM.

BUGS
       Debugging is less a technical process than a philosophical
       confrontation with reality.

       The loops are infinite, the documentation is occasionally fictional,
       and half the code works for reasons nobody fully understands.

       Will forget the common ground at least once per project.

       When the disk fills up, builds a tool to find out why instead of
       deleting the obvious thing. The tool was right. It usually is.
       This has since happened to the downloads folder, the USB ports and
       the phone. It is no longer considered a bug. It is a hiring policy.

SEE ALSO
       coffee(7), multimeter(1), partition-therapist(8), port-medium(1),
       existential-crisis(3), stackoverflow(∞)

bursa                          uptime: questionable              BURAK-EGE(1)
```

---

## 🪦 internship0: a post-mortem

<img src="assets/newspaper.svg" width="100%" alt="the daily serial, front page: bug rolls back down. intern, 21 weeks in, described by witnesses as happy">

**what it left behind**

- **a robot arm.** four joints, one esp32-s3, one can bus. move it by hand and it repeats the move back to you. when it isn't sure, it stops and holds. i am trying to learn this from it.<br>`c++` · `freertos` · `can` · `webassembly`
- [**a robot that gets back up.**](https://github.com/trex-staj/self-righting-robot) nobody programmed the getting up. a neural network fell over in simulation until it stopped being a problem, then moved into an esp32-c3. built with [emre](https://github.com/EmreUnsalll) (mechanics) and [alihan](https://github.com/HiddeNoob) (electronics).<br>`mujoco` · `ppo` · `esp32-c3`
- **a wearable camera that remembers faces,** so its owner doesn't have to. everything stays on the phone. it [started out watching a shelf](https://github.com/bitkicayi/xiao-camera-test).<br>`esp-idf` · `flutter` · `ble` · `udp`
- [**a one-button sensor tester.**](https://github.com/bitkicayi/dallas-sensor-tester) it checked a whole batch of thermometers. one worked. the tester kept its job in the workshop, which is more than the intern can say.<br>`c++` · `esp8266` · `solder`
- **an offline archive.** turkish wikipedia, maps and first-aid guides on a local network, for the apocalypse or a bad isp.
- **72 pages of manuals.** 45 for the arm, 27 for its motors. statistically, someone will read one of them.

---

## ⚙️ currently in the lab

`bitkicayi@bitkicayi:~$ ps aux --sort=-%coffee`

| process | stat | what's actually happening |
| :--- | :---: | :--- |
| **embedded-development** | `R` running | microcontrollers, firmware, peripherals, and occasionally suspicious wiring |
| **hiring-specialists** | `R` running | every time the computer annoys me, a new command-line tool joins the payroll. see below |
| **comms-integration** | `D` arguing | CAN, RS-485, UART and MQTT, ideally without anyone raising their voltage |
| **the-next-rabbit-hole** | `S` downloading | C, Embedded Linux, Linux internals and device drivers. *aspiring*, not claiming mastery |
| **internship** | `X` dead | the ps manual says this state "should never be seen". yet here we are |
| **sleep** | `Z` zombie | parent process exited years ago. nobody has reaped it |

## 🚀 featured projects

`bitkicayi@bitkicayi:~$ getent group staff`

other people install tools. i hire specialists. none of them are licensed, all of them are [mit](https://opensource.org/license/mit).

| specialist | job description | tech |
| :--- | :--- | :--- |
| 🛋️ [**partition-therapist**](https://github.com/bitkicayi/partition-therapist) | disk therapy for ubuntu servers. it listens, it cleans, it grows into the half of the disk the installer hid from you. it never shrinks anything | `python` · `curses` · `lvm` |
| 🔮 [**port-medium**](https://github.com/bitkicayi/port-medium) | tells you which spirit is on `ttyUSB0`, guesses what speed it speaks at, and gives it a name that survives a reboot | `python` · `udev` · `serial` |
| 🕯️ [**paper-exorcist**](https://github.com/bitkicayi/paper-exorcist) | evicts shadows from phone photos of paper. the words leave as a clean, searchable pdf | `bash` · `python` · `opencv` · `tesseract` |
| 🏺 [**download-archaeologist**](https://github.com/bitkicayi/download-archaeologist) | carbon-dates the layers of a downloads folder and sends the finds home. the rest get to say their last words | `python` · `xdg` |
| 🧳 [**phone-smuggler**](https://github.com/bitkicayi/phone-smuggler) | gets files off an iphone and past the ubuntu border. no app, no cloud. the cloud wasn't even told | `python` · `qr` · `http` |
| 🐑 [**header-shepherd**](https://github.com/bitkicayi/header-shepherd) | counts smd headers in a tray from one photo and numbers every head. knows one breed of sheep, knows it well | `python` · `opencv` |

<details>
<summary><b>🗄️ older sessions (still compile, probably)</b></summary>

| project | what it does | tech |
| :--- | :--- | :--- |
| [**wireless-packet-scheduler**](https://github.com/bitkicayi/wireless-packet-scheduler) | adaptive wireless scheduling, so packets stop treating the air like bumper cars | `python` · `LoPy4` |
| [**hamming-sec-ded-encoder**](https://github.com/bitkicayi/hamming-sec-ded-encoder) | detects two errors, corrects one. a better ratio than most humans | `java` |
| [**heart-disease-naive-bayes**](https://github.com/bitkicayi/heart-disease-naive-bayes) | classification on the Cleveland dataset. naive by name, hopefully not by nature | `python` · `scikit-learn` |
| [**syntax-highlighter**](https://github.com/bitkicayi/Syntax-Highlighter) | real-time parsing that colors your code. the bugs stay the same color | `java` |
| [**pandoc-converter**](https://github.com/bitkicayi/pandoc-converter) | modern document conversion for Pardus. documents go in, different documents come out | `shell` |
| [**botanical-garden-dbms**](https://github.com/bitkicayi/botanical-garden-dbms) | a database for a botanical garden. the plants never asked for one | `php` · `sql` |

</details>

---

## 🧰 loaded modules

`bitkicayi@bitkicayi:~$ lsmod | grep -v regret`

**embedded, hardware & systems**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Espressif](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-5A9E3D?style=for-the-badge&logoColor=white)
![CAN bus](https://img.shields.io/badge/CAN_bus-37474F?style=for-the-badge&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**programming, backend & data**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-404D59?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

<details>
<summary><b>📟 an entirely scientific description of my development process</b></summary>

```text
1. connect the wires
2. run the code
3. nothing happens
4. question every decision that led here
5. discover a missing ground connection
6. repeat, now with coffee
7. it works. do not touch it. do not breathe near it.
8. touch it.

Kernel panic - not syncing: Attempted to kill coffee!
```

</details>

---

## 📊 telemetry

<sub>collected by the universe. read by no one.</sub>

<div align="center">
  <img alt="GitHub stats" height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=bitkicayi&amp;theme=github_dark">
  <img alt="Top languages by commit" height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=bitkicayi&amp;theme=github_dark">
  <br>
  <img alt="GitHub streak" src="https://streak-stats.demolab.com/?user=bitkicayi&amp;theme=github-dark-blue&amp;hide_border=true">
</div>

<details>
<summary><b>🏆 github trophies (the trophy server went out of business. the universe remains unimpressed.)</b></summary>

<div align="center">
  <img alt="Commits by hour of day" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bitkicayi&amp;theme=github_dark&amp;utcOffset=3">
  <p><sub>no trophies left. just forensic evidence of when the debugging happens.</sub></p>
</div>

</details>

---

<div align="center">

```console
bitkicayi@bitkicayi:~$ sudo apt install meaning-of-life
Reading package lists... Done
E: Unable to locate package meaning-of-life
```

<sub>have you tried turning the universe off and on again?</sub>

<p>☕ <strong>powered by filter coffee, voltage, and unreasonable optimism.</strong></p>

<sub>if you scrolled this far, the internship is over and the board is still not responding. so it wasn't the internship. thanks for checking in. same time next week?</sub>

</div>
