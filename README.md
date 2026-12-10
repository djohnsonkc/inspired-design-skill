# Inspired Design

**Grounded in UX. Elevated by design intelligence.**

An AI design skill that combines foundational UX principles with creative direction, design judgment, and thoughtful craftsmanship to elevate digital experiences beyond the ordinary.

Built to help AI create experiences that are intuitive, distinctive, intentional, and visually compelling.

Because good design should be more than functional. It should be remarkable.

## About

Inspired Design is an open-source AI design skill from Inspired Effect, LLC, created to bring greater design intelligence to AI-assisted product development.

Rather than relying on predefined aesthetics, fashionable patterns, or generic design conventions, Inspired Design guides AI through a deliberate design process informed by the audience, purpose, context, and desired experience.

It works from a design brief, respects existing design systems, explores creative directions, and evaluates its own work against established UX and design principles before delivery.

Inspired Design is intended to be platform-independent, with integration methods tailored to individual AI tools and environments.

**Status: Experimental.** Currently being benchmarked and refined.

## Design Philosophy

Exceptional design begins with understanding people, their needs, and the tasks they want to accomplish. Visual creativity should elevate that experience, never compromise it.

Inspired Design brings together three complementary disciplines:

### UX Foundations

Establish an intuitive, accessible, and effective user experience through:

- User-centered design
- Information architecture
- Visual and informational hierarchy
- Clear navigation and wayfinding
- Cognitive load reduction
- Purposeful calls to action
- Progressive disclosure
- Interaction design
- Accessibility and inclusive design
- Responsive design
- Consistency and predictability
- Meaningful feedback and interaction states

### Design Intelligence

Move beyond predictable design conventions through deliberate creative decisions:

- Creative exploration and conceptual thinking
- Art direction and visual storytelling
- Composition, balance, and rhythm
- Expressive typography
- Purposeful color relationships
- Meaningful imagery and illustration
- Distinctive visual identity
- Intentional motion and interaction
- Design decisions informed by audience and context

The goal is not to impose a particular aesthetic, but to help AI determine which design choices best serve each unique experience.

### Thoughtful Craftsmanship

Carry design intent through implementation and refinement:

- Design system fidelity
- Attention to visual detail
- Functional and accessible interactions
- Consistent component behavior
- Responsive layouts
- Complete interaction states
- Visual and functional evaluation
- Honest reporting of what has and has not been verified

Creativity does not excuse poor usability. Visual polish does not excuse incomplete functionality. Each builds upon the other.

## What Inspired Design Supports

Inspired Design can guide AI-assisted design and development across a variety of digital experiences:

- Websites and landing pages
- Web and mobile applications
- Dashboards and data-rich interfaces
- Product prototypes
- Individual pages and screens
- Components and design systems
- User flows and interactions
- Existing interface improvements
- UX and visual design reviews

## Design Modes

Inspired Design adapts its approach to the nature and scope of the work.

| Mode | Purpose |
| --- | --- |
| **Create** | Establish a distinctive design direction for a new experience. |
| **Extend** | Add functionality or interfaces while respecting an existing design system. |
| **Refine** | Improve usability, visual quality, and craftsmanship without unnecessarily changing existing behavior. |
| **Audit** | Evaluate an existing experience and identify opportunities for improvement without modifying it. |

## How It Works

Inspired Design guides AI through a structured design process, scaled to the complexity of the task.

1. **Understand**  
   Establish the audience, purpose, primary tasks, desired experience, and constraints.

2. **Establish design authority**  
   Determine whether to follow an existing design system, extend it thoughtfully, or establish a new visual language.

3. **Explore**  
   Study relevant inspiration, identify transferable design principles, and explore meaningful creative directions.

4. **Plan**  
   Establish information hierarchy, interaction flows, layout, typography, color, and visual direction before implementation.

5. **Build**  
   Apply UX principles and thoughtful craftsmanship to create a functional, accessible, and cohesive experience.

6. **Evaluate and refine**  
   Review the result against established quality criteria, identify unnecessary or generic design choices, and resolve issues within scope.

The process encourages AI to question its defaults, justify its decisions, and distinguish intentional design choices from habitual patterns.

## Installation & Integration

Inspired Design is intended for use with AI coding agents and assistants that support reusable skills or custom instructions.

Integration methods vary by platform.

### AI Coding Agents

For environments that support the `skills` CLI, install directly from this repository:

```bash
npx skills add https://github.com/djohnsonkc/inspired-design-skill
```

### Manual Installation

Clone the repository:

```bash
git clone https://github.com/djohnsonkc/inspired-design-skill
```

Copy the `skills/inspired-design` directory into the appropriate skills directory for your AI coding agent.

For example, with Claude Code on macOS or Linux:

```bash
mkdir -p ~/.claude/skills
cp -r inspired-design-skill/skills/inspired-design ~/.claude/skills/
```

Consult your AI platform's documentation for its supported skill format, installation location, and configuration requirements.

### AI Applications

For AI applications that support custom skill uploads, download `inspired-design-skill.zip` from the latest release, when available, and follow the application's installation instructions.

Custom skill availability may depend on your platform, account, or organization settings.

### Direct Instructions

Inspired Design can also be used without installing a skill.

Copy the contents of the [design instructions](docs/CLAUDE-INSTRUCTIONS.md) into a supported environment, such as:

- AI project instructions
- Custom assistant instructions
- Repository-level agent instructions
- The beginning of an AI conversation

These instructions provide a condensed version of the Inspired Design methodology.

### Platform Compatibility

Inspired Design's core design principles are not tied to a particular AI model or provider.

Platform-specific installation, skill discovery, reference loading, and verification capabilities may vary. Compatibility with additional AI environments will be documented as it is evaluated.

## Using Inspired Design

Describe what you want to create, extend, refine, or evaluate as you normally would.

For more intentional results, use the provided [design brief template](skills/inspired-design/templates/DESIGN-BRIEF.md) to communicate:

- Who the experience is for
- What users need to accomplish
- Why the experience matters
- How the experience should feel
- Existing design systems and constraints
- Creative inspiration and references
- Desired outcomes and acceptance criteria

Inspired Design uses this context to guide its design decisions rather than applying a predetermined visual style.

You do not need to be a designer to use Inspired Design. The skill helps translate your ideas, requirements, and preferences into a more deliberate design direction.

## Design Systems

Inspired Design recognizes that exceptional design does not always mean creating something new.

When working within an established product, consistency, familiarity, and system fidelity may be more valuable than introducing a new visual direction.

Inspired Design supports three levels of design freedom:

| Policy | Approach |
| --- | --- |
| **Strict** | Work within approved components, patterns, and design tokens. |
| **Controlled Extension** | Respect the existing system while proposing justified additions. |
| **Creative Freedom** | Establish a cohesive visual language informed by the audience, purpose, and desired experience. |

Existing product requirements, accessibility standards, and design system constraints take precedence over aesthetic preferences.

## Quality and Verification

Inspired Design encourages AI to evaluate its work beyond whether the code compiles or the interface appears visually attractive.

Evaluation considers:

- Purpose and usability
- Information hierarchy and composition
- Interaction and workflow
- Accessibility
- Responsiveness
- Content clarity and accuracy
- Functional implementation
- Design system fidelity
- Visual distinctiveness
- Craftsmanship

Where the necessary tools are available, AI is instructed to render and inspect the actual experience, perform relevant checks, and refine the result.

Evaluation outcomes are reported as **Pass**, **Needs work**, or **Not verified**, supported by available evidence.

Inspired Design does not assume that a design is successful simply because it has been generated.

## Credits

Created by Dywayne Johnson (Inspired Effect, LLC) in collaboration with Claude (Anthropic) and ChatGPT (OpenAI).

Inspired Design draws upon established UX principles, design practices, and publicly available design resources documented in [SOURCES.md](docs/SOURCES.md).

Third-party resources serve as references for learning and inspiration, not as templates to reproduce.

## License

Inspired Design is open source and available under the [MIT License](LICENSE).