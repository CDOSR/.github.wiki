# Getting Started Guide

Welcome to CoderDojo Oradea Space Robotics! This guide will help you get set up and ready to contribute to our projects. Follow these steps to become an effective team member.

## First Steps

### 1. Complete Your Onboarding

- [ ] Join our Discord server (ask your team lead for an invitation)
- [ ] Set up your GitHub account and join our organization
- [ ] Get access to our shared Google Drive
- [ ] Review the team structure and find your assigned mentor
- [ ] Schedule an introductory meeting with your team lead

### 2. Set Up Your Development Environment

#### Install Required Software

**Basic Tools:**
- Git ([[Download](https://git-scm.com/downloads)](https://git-scm.com/downloads))
- GitHub Desktop (optional, [[Download](https://desktop.github.com/)](https://desktop.github.com/))
- Visual Studio Code ([[Download](https://code.visualstudio.com/)](https://code.visualstudio.com/))

**Programming Tools:**
- Python 3.10+ ([[Download](https://www.python.org/downloads/)](https://www.python.org/downloads/))
- Arduino IDE ([[Download](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software)) or PlatformIO ([[Download](https://platformio.org/install)](https://platformio.org/install))

**Hardware Design:**
- KiCad for PCB design ([[Download](https://kicad.org/download/)](https://kicad.org/download/))
- Fusion 360 for 3D modeling

#### Configure Git

```bash
# Set your username and email
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Set up SSH for easier GitHub authentication (optional)
ssh-keygen -t ed25519 -C "your.email@example.com"
# Then add the SSH key to your GitHub account
```

### 3. Clone Our Repositories

```bash
# Clone the current competition repository
git clone https://github.com/CoderDojoOradeaSpaceRobotics/CanSat2025.git

# Clone our documentation templates
git clone https://github.com/CoderDojoOradeaSpaceRobotics/Document-templates.git
```

## Understanding Our Workflow

### Git Workflow

We follow a branching model with these main branches:

1. `main` - Production code, stable and tested
2. `develop` - Integration branch for ongoing development
3. Feature branches - Named as `feature/your-feature-name`
4. Fix branches - Named as `fix/bug-description`

**Basic Workflow:**

```bash
# Start from develop branch
git checkout develop
git pull

# Create a new feature branch
git checkout -b feature/my-new-feature

# Make changes and commit
git add .
git commit -m "[component] Add descriptive message"

# Push to GitHub
git push -u origin feature/my-new-feature

# Then create a Pull Request on GitHub
```

### Pull Request Process

1. Create a PR from your feature branch to `develop`
2. Fill in the PR template with:
   - What changes you made
   - How to test your changes
   - Any relevant screenshots
3. Request a review from at least one team member
4. Address any feedback and make necessary changes
5. Your PR will be merged once approved

## Project Structure

Our project repositories typically follow this structure:

```
repository/
├── hardware/             # Hardware designs
├── firmware/             # Embedded code

├── data/                 # Data collection and analysis
├── documentation/        # Project documentation
└── assets/               # Media files
```

Familiarize yourself with this structure and where your work fits in.

## Your First Tasks

New team members typically start with these tasks:

1. **Setup verification** - Run the test scripts to ensure your environment is configured correctly
2. **Documentation review** - Read through project requirements and existing documentation
3. **"Hello World" task** - Complete a simple assigned task in your area of interest
4. **Pair programming** - Work with an experienced team member on a small feature

## Learning Path

Depending on your interests, you might focus on:

### Hardware Track
1. Learn to use our CAD tools
2. Understand PCB design basics
3. Study sensor integration
4. Practice soldering and assembly

### Software Track
1. Learn Python fundamentals
2. Study our data analysis pipeline
3. Understand microcontroller programming
4. Practice with communication protocols

### Documentation Track
1. Learn LaTeX for technical documentation
2. Study competition requirements
3. Practice creating diagrams and visualizations
4. Understand technical writing standards

## Getting Help

Don't hesitate to ask for help! Here's how:

- **Technical questions**: Post in the appropriate Discord channel
- **Git/GitHub issues**: Ask in #github-help channel
- **Hardware questions**: Talk to our hardware team lead
- **Software questions**: Ask in #software-help channel
- **Documentation**: Check our wiki or ask in #documentation channel

## Next Steps

After completing this guide:
1. Review our [Team Resources](./Team-Resources) page
2. Check out the [[current project milestones](https://github.com/CDOSR/CanSat2025/milestones)](https://github.com/CDOSR/CanSat2025/milestones)
3. Attend the next team meeting (see calendar)
4. Schedule a check-in with your mentor

---

Welcome aboard! We're excited to have you join our team. If you have any questions about this guide, please reach out to your team lead or mentor.