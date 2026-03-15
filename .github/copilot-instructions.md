# SSP Wiki Development Guide

## Project Overview
This is the community documentation wiki for the Percussa SSP, a Eurorack modular synthesizer system. The wiki documents factory modules, third-party modules, and user tips/tricks.

## Architecture & Technology Stack
- **Hardware**: ARM Cortex-A17 quad-core processor, Linux-based OS with SYNTHOR application
- **Audio I/O**: 16 inputs/8 outputs, DC-coupled (-5V to +5V), 32-bit at 48/96/192kHz
- **Module Development**: VST plugins compiled for ARM using JUCE or VST SDK; RNBO runtime for Max patches
- **Documentation Structure**: GitHub wiki with consistent module documentation format

## Development Workflows

### Module Documentation
Follow the established pattern in existing module files (e.g., `VCA.md`, `LFO.md`):
- **Overview**: Brief description and model reference
- **Documentation**: Links to wiki and forum threads
- **Parameters**: Table of controllable parameters
- **Inputs/Outputs**: Signal flow documentation
- **Usage**: Basic patching examples
- **Tips n' Tricks**: Workarounds and advanced techniques

### Contributions
- Edit via GitHub web interface (WYSIWYG or Markdown)
- Use sub-pages for organization: `[[Title|Page-Name]]`
- Maintain consistent style across similar content
- Link to Percussa forum for discussions

### Third-Party Module Development
- Use SSP-SDK from https://github.com/percussa/ssp-sdk
- ARM cross-compilation required (Intel/Mac development environments won't work)
- JUCE framework recommended (GPL for free use, requires source publication)
- RNBO for visual programming (see `RNBO-tips-n-tricks.md` for customization)
- Linux environment essential for building

## Key Conventions

### Naming & Structure
- Module files: Uppercase abbreviations (VCA.md, LFO.md)
- Categories: Factory vs. third-party modules
- Links: Always include both wiki and forum references

### Content Organization
- Avoid overly long pages; use sub-pages
- Group related tips in `Tips-n'-Tricks.md`
- Reference specific forum threads for detailed discussions

### Licensing & Distribution
- GPL licensing for JUCE-based free development
- Source code publication required for GPL modules
- Commercial licensing available for closed-source work

## Essential Resources
- **Forum**: https://forum.percussa.com (primary community hub)
- **SDK**: https://github.com/percussa/ssp-sdk
- **RNBO Examples**: https://github.com/thetechnobear/rnbo.example.ssp
- **Hardware Specs**: See `Hardware.md` for technical details

## Common Patterns
- Audio signals: -5V to +5V range, DC-coupled
- Control voltages: Standard Eurorack conventions
- Sample rates: 48kHz default, up to 192kHz supported
- Module I/O: Generic naming (IN-1, OUT-1) unless customized in RNBO</content>
<parameter name="filePath">/Users/kodiak/projects/SSP.wiki/.github/copilot-instructions.md