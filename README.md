<div align="center">
  <h1>hi, i'm burak ege 👋</h1>
  <p><strong>computer engineering student · embedded systems enthusiast · aspiring low-level engineer</strong></p>
  <p><em>a carbon-based peripheral, currently attached to a breadboard.</em></p>
  <p>
    <a href="https://www.linkedin.com/in/burak-ege-yasar/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"></a>
    <a href="https://github.com/bitkicayi"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  </p>
  <p>
    <img alt="build: passing (allegedly)" src="https://img.shields.io/badge/build-passing%20%28allegedly%29-brightgreen?style=flat-square">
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
[    0.133700] internship0: long-term embedded systems session started
[    1.024000] firmware: c++ loaded, web control panel attached
[    2.718281] uart0: ttyS0 at 115200 baud, rx/tx swapped (again)
[    3.141592] can0: bus-off, peer refused to acknowledge my existence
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
       burak-ege [--internship=long-term] [--coffee=filter] [--sleep=optional]

DESCRIPTION
       Computer engineering student at Bursa Technical University.
       Spends most days having existential crises in front of a heap of
       wires, sensors and randomly blinking LEDs, building embedded systems
       that run purely on voltage and stubbornness: Raspberry Pi, STM32,
       ESP32, and other tiny pieces of silicon that question his...
       ...that question everyone's intelligence equally.

       Currently in a long-term internship: C++ firmware, hardware
       integration, and web interfaces that make embedded devices slightly
       less miserable to interact with. An AI assistant confidently
       generates code; the human confidently pretends to understand it.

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

SEE ALSO
       coffee(7), multimeter(1), partition-therapist(8),
       existential-crisis(3), stackoverflow(∞)

bursa                          uptime: questionable              BURAK-EGE(1)
```

---

## ⚙️ currently in the lab

`bitkicayi@bitkicayi:~$ ps aux --sort=-%coffee`

| process | stat | what's actually happening |
| :--- | :---: | :--- |
| **embedded-development** | `R` running | microcontrollers, firmware, peripherals, and occasionally suspicious wiring |
| **device-interfaces** | `R` running | web-based monitoring and control panels for hardware that would rather not be monitored |
| **comms-integration** | `D` arguing | CAN, RS-485, UART and MQTT, ideally without anyone raising their voltage |
| **robot-joints** | `R` twitching | four actuators on one CAN bus, slowly being convinced to become an arm. the e-stop is the most tested feature |
| **tiny-eyes** | `S` watching | an esp32 with a camera, learning faces. so far it mostly recognizes the shelf |
| **the-next-rabbit-hole** | `S` downloading | C, Embedded Linux, Linux internals and device drivers. *aspiring*, not claiming mastery |
| **sleep** | `Z` zombie | parent process exited years ago. nobody has reaped it |

## 🚀 featured projects

`bitkicayi@bitkicayi:~$ ls ~/projects -t | head`

| project | what it does | tech |
| :--- | :--- | :--- |
| [**partition-therapist**](https://github.com/bitkicayi/partition-therapist) | disk therapy for ubuntu servers. it listens, it cleans, it grows into the half of the disk the installer hid from you. it never shrinks anything | `python` · `curses` · `lvm` |
| [**paper-exorcist**](https://github.com/bitkicayi/paper-exorcist) | evicts shadows from phone photos of paper. the words leave as a clean, searchable pdf | `bash` · `python` · `opencv` · `tesseract` |
| [**xiao-camera-test**](https://github.com/bitkicayi/xiao-camera-test) | gave a thumb-sized esp32-s3 an eye and its own wi-fi. it streams a shelf in full hd. the shelf declined to comment | `c` · `esp-idf` · `platformio` |
| [**dallas-sensor-tester**](https://github.com/bitkicayi/dallas-sensor-tester) | finds out which DS18B20 sensors in the workshop are alive. one was. employee of the month | `c++` · `nodemcu` |
| [**wireless-packet-scheduler**](https://github.com/bitkicayi/wireless-packet-scheduler) | adaptive wireless scheduling, so packets stop treating the air like bumper cars | `python` · `LoPy4` |

<details>
<summary><b>🗄️ older sessions (still compile, probably)</b></summary>

| project | what it does | tech |
| :--- | :--- | :--- |
| [**hamming-sec-ded-encoder**](https://github.com/bitkicayi/hamming-sec-ded-encoder) | detects two errors, corrects one. a better ratio than most humans | `java` |
| [**heart-disease-naive-bayes**](https://github.com/bitkicayi/heart-disease-naive-bayes) | classification on the Cleveland dataset. naive by name, hopefully not by nature | `python` · `scikit-learn` |
| [**syntax-highlighter**](https://github.com/bitkicayi/Syntax-Highlighter) | real-time parsing that colors your code. the bugs stay the same color | `java` |
| [**pandoc-converter**](https://github.com/bitkicayi/pandoc-converter) | modern document conversion for Pardus. documents go in, different documents come out | `shell` |
| [**botanical-garden-dbms**](https://github.com/bitkicayi/botanical-garden-dbms) | a database for a botanical garden. the plants never asked for one | `php` · `sql` |

</details>

--- | :--- | :--- |
| [**paper-exorcist**](https://github.com/bitkicayi/paper-exorcist) | evicts shadows from phone photos of paper. the words leave as a clean, searchable pdf | `bash` · `python` · `opencv` · `tesseract` |
| [**wireless-packet-scheduler**](https://github.com/bitkicayi/wireless-packet-scheduler) | adaptive wireless scheduling, so packets stop treating the air like bumper cars | `python` · `LoPy4` |
| [**hamming-sec-ded-encoder**](https://github.com/bitkicayi/hamming-sec-ded-encoder) | detects two errors, corrects one. a better ratio than most humans | `java` |
| [**heart-disease-naive-bayes**](https://github.com/bitkicayi/heart-disease-naive-bayes) | classification on the Cleveland dataset. naive by name, hopefully not by nature | `python` · `scikit-learn` |
| [**syntax-highlighter**](https://github.com/bitkicayi/syntax-highlighter) | real-time parsing that colors your code. the bugs stay the same color | `java` |
| [**pandoc-converter**](https://github.com/bitkicayi/pandoc-converter) | modern document conversion for Pardus. documents go in, different documents come out | `shell` |
| [**botanical-garden-dbms**](https://github.com/bitkicayi/botanical-garden-dbms) | a database for a botanical garden. the plants never asked for one | `php` · `sql` |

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

<sub>if you scrolled this far, the board is still not responding. thanks for checking in. same time next week?</sub>

</div>
