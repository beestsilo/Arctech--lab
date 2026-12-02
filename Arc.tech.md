[Skip to main content](#main)

# Understand Computing From the Inside Out.

Take computer hardware apart in 3D, run small working simulations and learn how a computer works, one step at a time.

Browse topics and see your progress

## Where you left off

## Browse by topic

## Practice

A practice quiz with hints and feedback after every answer is on the page, also reachable from Simulate.

Arc.tech — Interactive Computing Lab

## 3D component

Welcome to Arc.tech, your interactive computing lab. Explore computer components in 3D, see how they work, and learn computer science step by step. Built for students, beginners and curious minds.

## CPU–RAM–bus instruction cycle

Teaching model, not a cycle-accurate simulator: an accumulator machine with 8-bit words and 16 words of RAM (instruction = opcode nibble + address nibble). Values are shown in decimal, with hex marked h; results wrap modulo 256. Real CPUs pipeline, use caches and differ in encoding. Edit the RAM data cells to see how results change.

## RAM (address, contents)

Gold outline: PC points here. Shaded: address currently on the address bus. Program cells are fixed; data cells are editable.

## Trace (newest first)

## Cache hit / miss simulation

Simplified model: direct-mapped cache with 4 lines, 16 memory blocks, line = block mod 4, tag = block ÷ 4. Real caches differ (associativity, line size, policies). Start state: all lines empty.

## Virtual machine resource allocation

Conceptual model with illustrative values: a host with 8 cores and 16 GB of RAM. RAM is reserved per VM (admission control). vCPUs can be overcommitted up to the ratio you choose, and a round-robin scheduler gives vCPUs turns on the cores each tick. It is not a model of any specific hypervisor, and the numbers are not measurements.

vCPUs RAM (GB) Overcommit : 1

## Keyboard matrix scan

Teaching model: a 4 × 4 key matrix (16 keys). The controller drives one row at a time and reads the four columns. Tap keys to press or release them. Try Q, W and A together with diodes off. Real keyboards differ in size, wiring and firmware.

[x] Diode on every key

## Number base converter

Convert between decimal, binary and hexadecimal. Whole numbers up to 4,294,967,295 (32 bits) are supported. It shows the place-value working for binary input and how the value looks in 8 bits.

## Library

## Privacy

Last updated 15 November 2026

**In short:** no accounts, no cookies, no tracking. Your progress stays on your device, and one button deletes it.

Arc.tech does not ask you to create an account, does not collect your name or contact details, does not show adverts, does not run analytics and does not set cookies.

### What is saved on your device

Your progress is saved in your browser’s local storage under one key called `arc`. It holds the 3D components you opened, the entries you marked as studied, your latest quiz score, your light or dark theme choice and whether you closed the storage notice. It stays on your device. It is not sent to us or to anyone else, we cannot see it, and it does not sync between devices.

### Cookies

Arc.tech’s own code sets no cookies. The company that hosts the site may keep ordinary technical logs, such as your IP address and browser type, to keep the service secure and running.

### Third-party services

To show 3D models, your browser downloads the open-source Three.js library from the jsDelivr content delivery network (cdn.jsdelivr.net). As with any file request, this lets jsDelivr see your IP address and basic request details. Arc.tech sends them nothing else. Source links in the library lead to other organisations’ websites, which have their own policies. Arc.tech uses no other third-party scripts, fonts or trackers.

### If you contact us

If you email or phone us, we receive what you choose to share, such as your email address or number and your message. We use it only to reply, and we do not add you to a mailing list. We send no newsletters or marketing emails, so there is no unsubscribe step.

### Children

Arc.tech is made for students. It asks for no names, ages, photos or accounts, so it collects no personal data from children. If you are under 18, please ask a parent, guardian or teacher before you email or phone us.

### Delete your data

One button removes everything Arc.tech has saved on this device. To ask us to delete an email or message you sent us, write to [hellobeestsilo@gmail.com](mailto:hellobeestsilo@gmail.com).

### Our approach

We follow the basic principles of the Kenya Data Protection Act, 2019: collect only what is needed, use it only for the reason given, and keep it no longer than necessary. If we ever add accounts, analytics or any other collection of data, we will update this page first.

## Terms of use

Last updated 15 November 2026

**In short:** Arc.tech is free and for learning. Do not rely on it for repairs or electrical work, and only test security tools on things you own or have permission to test.

### Using Arc.tech

Arc.tech is a free learning site. You do not need an account. Nothing on the site is for sale, and there are no subscriptions, fees or hidden charges, so no refund policy applies.

### For learning only

The library, 3D models and simulations are written to help you learn. The models are simplified educational approximations, not manufacturer designs, and the entries have not yet been checked against the linked sources. Do not rely on them for repairs, electrical work, safety decisions or security testing. Never open or work on equipment connected to mains power; ask a qualified technician.

### Referral Combo

The Referral Combo pages are general guidance about tools, skills and ways people work online. They are not financial, legal or career advice. Income is never guaranteed and varies widely. Links go to official websites; prices and free plans change, so check the official site before you sign up.

### Security hardware

Information about security tools is for learning and for authorised testing. Use such tools only on devices and systems that you own or have clear permission to test.

### Fair use of the site

Please do not try to disrupt or overload the site, or pass off Arc.tech’s content as your own.

### Ownership and credits

The Arc.tech name, logo, text, 3D models and code belong to beest.silo unless the Credits page says otherwise. You are welcome to use the site for your own learning and for teaching. Please ask before copying large parts of it.

### Other people’s names

Product and company names, such as Arduino, Raspberry Pi, Flipper Zero and YubiKey, belong to their owners and are used only to identify products. Arc.tech is not connected with, or endorsed by, those companies.

### No guarantees

The site is provided as it is, and we may change or remove content at any time. As far as the law allows, beest.silo is not responsible for loss that results from using the site. Nothing here limits any right you have under the law.

### Questions

Write to [hellobeestsilo@gmail.com](mailto:hellobeestsilo@gmail.com).

## Accessibility

Last updated 15 November 2026

**In short:** you can use Arc.tech with a keyboard, the text meets contrast standards, and the moving background can be paused.

We want everyone to be able to use Arc.tech.

### What we have done

Every button, link and field can be used with a keyboard (Tab, Shift+Tab, Enter and Space) and shows a visible focus outline. A Skip to main content link is the first item on every page. Text meets the WCAG 2.1 AA contrast ratio (4.5 to 1 for normal text) in both the dark and the light theme; we checked every page with an automated scan. The logo has a text description, decorative images are hidden from screen readers, and search and input fields have labels. Pages adapt from phone to desktop widths, and the moving Home background can be paused with a button (it starts paused if your device asks for reduced motion).

### Known limits

The 3D viewer is turned by dragging and pinching. As alternatives, every part can be chosen from a list of buttons, the explode, assemble, step and reset buttons work with a keyboard, and the written explanation is always shown. We have not yet tested Arc.tech with screen readers, so some parts may be harder to use than they should be.

### Tell us about a problem

If something is hard to use, write to [hellobeestsilo@gmail.com](mailto:hellobeestsilo@gmail.com) and tell us the page and what happened. We will try to fix it.

## Credits and licences

**In short:** Three.js (MIT licence) draws the 3D models. The rest was made by, or supplied by, the Arc.tech owner.

### 3D library

Three.js, copyright its authors, released under the MIT licence. [threejs.org](https://threejs.org). It is loaded from the jsDelivr network when you open a 3D model.

### Fonts

No fonts are downloaded. Arc.tech uses the typefaces already on your device.

### Logo

The Arc.tech logo was supplied by the project owner.

### 3D models and icons

The models are simple shapes made for Arc.tech with Three.js, and the icons are drawn as inline SVG. No third-party 3D model files or icon sets are used.

### Home page background

The moon and Earth image on the Home page was supplied by the project owner.

### Text

The library text is original educational writing. The Sources sections point to the organisations named; Arc.tech does not copy their documents.

### Names

Product and company names belong to their owners. See the Terms of use. In Referral Combo, the round badges are simple letter marks drawn for Arc.tech, not official logos, and every tool link leads to the owner’s own website. Arc.tech adds no referral codes to those links.

## About Arc.tech

Arc.tech is an interactive computing and computer architecture learning platform that helps students and technology enthusiasts understand how computers work from the inside out. Explore computer hardware through a component library, interactive 3D models, simulations, and practical learning activities.

Our mission is to make computing easier to understand through hands-on digital exploration.

A product by beest.silo.

## Contact us

Operated by

beest.silo

Email

[hellobeestsilo@gmail.com](mailto:hellobeestsilo@gmail.com)

Phone

0798439973

Founder / Project Creator

Ian Bundi

A product by beest.silo.

## Referral Combo

Referral Combo is a free guide to skills, tools and ways people work online. Income is never guaranteed and varies widely. Links go to each tool’s official website; Arc.tech earns nothing from them and adds no referral codes. Free plans and prices change, so check the official site.

### More paths to explore

Progress and theme are saved on this device only. No cookies.

A product by beest.silo.