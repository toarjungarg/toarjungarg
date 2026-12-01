# Arjun Garg

First-year Mechatronics Engineering student at the University of Waterloo, looking for a Summer 2027 co-op in software, electrical, or mechanical engineering.

Most of what I've built so far has been small vehicles and robots, and most of what I've learned came from working out why they've stopped working. Lately I've also been writing software tools I use every day.

[Website](https://arjungarg.me) · [LinkedIn](https://www.linkedin.com/in/toarjungarg/) · arjun.garg@uwaterloo.ca

### What I'm working on

- **Midnight Sun Solar Car Team**, on the electrical and dynamics subteams. I'm drawing the schematic for a buck converter (DC step-down) as my electrical onboarding project, and I finished the dynamics subteam's SolidWorks onboarding models.
- **Baja SAE**, on the electrical subteam.
- **[keyboard-screen](https://github.com/toarjungarg/keyboard-screen)**, a keyboard with a small flip-up screen along the top that shows whatever messages you set. I'm doing the hardware and PCB, and my friend David is doing most of the coding.
- Learning Altium for PCB design and MATLAB for analysis.

### Projects

**[OsteoFlow](https://github.com/toarjungarg/OsteoFlow)**: 2nd place, WEC Re-Engineering Challenge (Fall 2026)

My partner and I redesigned the Purifaaya, a ceramic water filter from Uganda, so that it removes fluoride and can add zinc as an option. I sized a sealed constant-head reservoir with Darcy's law so the gravity-fed flow stays steady as the water level drops (an estimated 7 L/hr, up from 4.5 to 5 L/hr). I built the 11-part SolidWorks assembly around the original ceramic pot.

**[CodePDF](https://github.com/toarjungarg/CodePDF)**: VS Code extension, on the [Marketplace](https://marketplace.visualstudio.com/items?itemName=toarjungarg.codepdf)

It opens PDFs in a VS Code tab and exports code files (C, C++, Python and many more) as printable, syntax-coloured PDFs. I built it for my own assignments, so I can read the handout next to my code without leaving VS Code. I wrote the tokenizers from scratch and covered the extension with automated tests. Everything runs on your computer, with no account and no network access. *TypeScript, VS Code API, PDF.js, PDFKit*

**[Deadline Tracker](https://github.com/toarjungarg/deadline-tracker)**: Chrome extension I use daily

It puts my Learn and Crowdmark deadlines into one Google Calendar. At first the sites rejected its requests with 401 and 403 errors. Reading each site inside its own tab fixed that, because the extension then uses the login already open in Chrome. It signs in to Google with OAuth and only asks for access to the one calendar it creates. *JavaScript, Manifest V3, Google Calendar API*

**[Ad-Blocker](https://github.com/toarjungarg/Ad-Blocker)**: Chrome extension

I built it to learn how ad blocking actually works. It blocks ad and tracker requests with Chrome's `declarativeNetRequest` rules, hides leftover ad boxes with CSS, and has a popup with a per-page blocked count and a per-site off switch. It collects and sends nothing.

**[Autonomous Waste-Sorting Robot](https://github.com/toarjungarg/MTE-100-Course-Project)**: MTE 100 (Fall 2026)

A VEX IQ robot, built by a team of 4, that sorts waste into garbage, recycling and compost. I wrote the C++ that reads each item's colour tag to pick the bin, and that checks bin fullness with a distance sensor so the robot never pushes into a full bin. It sorted into all 3 bins at our final demo.

**PulseRide**: three-wheeled city vehicle, Best Prototype (SHAD 2025, Memorial University)

I was the team engineer on a rickshaw-inspired electric three-wheeler for downtown Vancouver, and owned the energy-efficiency work and the CAD. I calculated the RPM band the motor needed at downtown speeds, then built a mini-prototype from CAD-modelled, 3D-printed parts and custom circuit boards. Partway through, the gearbox started failing under vibration. The housing was flexing and pulling the gears out of alignment, so I redesigned it, and I learned KiCad to clean up the PCB layout. At SHAD I also led the design of our team's underwater ROV, which posted the fastest time.

**FIRST Robotics, Team 1325 Inverse Paradox** (2024–25)

I worked on the drive shaft and helped track down intermittent failures across the robot. One recurring in-match shutdown looked mechanical, but it came down to the controller code demanding more than the electrical system could actually deliver. The team reached the district finals at the Ontario Provincial Championship and won the Quality Award.

### Outside engineering

I founded [CandyForKids.org](https://candyforkids.org) in 2016 to get excess Halloween candy to children in developing countries. It started with me giving away my own leftover candy on family trips. Now it has donation boxes across the GTA and does international distributions every year, with 2,000+ candy bags donated so far. I still run it part-time from Waterloo.

### Tools

**Mechanical:** SolidWorks, ANSYS, AutoCAD, 3D printing

**Electrical:** KiCad, soldering, Arduino, breadboarding, Altium (learning)

**Software:** C++, Python, JavaScript, TypeScript, HTML/CSS, SQL, Git, MATLAB (learning)
