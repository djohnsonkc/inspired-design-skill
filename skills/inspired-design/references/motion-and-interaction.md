# Motion and interaction

How to decide what moves and responds, so behavior carries the concept instead of decorating it. Use it to diagnose and find alternatives, not as effects to copy. Under Strict or Controlled extension, `system-fidelity.md` decides what may be applied, and the system's motion tokens set timing.

When the brief does not ask for a cinematic or immersive experience, stillness is a valid answer. Motion is one avenue of creative excellence, not its measure; more is never better, and spectacle never makes up for weak usability.

## When the brief asks for cinematic or immersive
An explicit request is a commitment, not a license to stay still. Deliver at least one genuinely choreographed sequence that carries the concept: a scroll-driven scene, a staged transition or an interactive spatial moment, chosen from the sections below by what the concept needs. A fade-in or a hover effect does not meet it. State its performance budget in the plan and build its reduced-motion version. Every guard still holds: content and controls never wait on it, scrolling is never hijacked, and it never replaces a clear path through the task.

## Motion as a design language

Decide motion with the concept, not after the static design. For each thing that moves, answer: what moves and why; what triggers it; where attention should go; what relationship or change it shows; what stays still; when it stops; how often people will see it; and whether the design still works without it. If not, fix the content.

Kinds of motion, by job:
- **Functional:** feedback and state changes.
- **Communicative:** cause and effect, origin, sequence, hierarchy.
- **Expressive:** personality the brief asks for.
- **Atmospheric:** ambient mood that never competes with reading or tasks.

Intensity vocabulary, for describing a direction, never a brief field: Functional, Refined, Expressive, Cinematic, Immersive. Higher is not better. Choose what the audience, purpose and content support; a tool kept Functional can be a product's most accomplished surface.

## Choreography
- **Purpose:** make several moving parts read as one statement.
- **Helps:** first arrivals, view changes, state changes that affect several parts.
- **Hurts:** everything moving at once; staggers people wait through; the same sequence on every visit.
- **Alternatives:** one lead with followers; a single simultaneous change when the parts are one unit; no motion for repeated work.
- **Execution:** choose one lead element and order the rest by reading order or cause. Give durations and easings roles (feedback, transition, entrance, ambient). New input interrupts any animation from wherever it is. Content and controls are usable immediately; never make people wait for decoration. Repeated encounters get shorter and quieter.
- **Verify:** name the lead; interact mid-animation; revisit and confirm it is quieter.

## Scroll storytelling
- **Purpose:** let a narrative unfold as people move through it.
- **Helps:** stories, launches, explaining a process or mechanism in stages.
- **Hurts:** tools, reference content, anything people scan or revisit; content hidden until the right position.
- **Alternatives:** scroll-triggered (plays once when reached; enough for most needs); scroll-linked (progress tied to position; for showing change across a range, such as assembly or growth over time); a static sequence of well-composed sections.
- **Execution:** people keep control of scroll speed and direction; never hijack either. Pin sparingly, briefly, and only where the change needs a fixed frame. Content is readable at every scroll position, including mid-transition and after a jump link or reload. Long sequences show progress and can be skipped. Web: native scroll-driven animations first, script only where they fall short, and a readable static layout where unsupported.
- **Verify:** scroll slowly, fast, by keyboard and by jump link; stop at random points and read; repeat narrow and with reduced motion.

## Transitions and continuity
- **Purpose:** keep people oriented when views or states change.
- **Helps:** a detail opened from a list, expanding panels, reordering, moving between related views.
- **Hurts:** theatrical changes on every navigation; motion implying a relationship that does not exist.
- **Alternatives:** a shared-element transition when an object persists across views; a crossfade when the relationship is not spatial; an instant change for frequent navigation.
- **Execution:** elements move from their origin and back to it. Transitions never delay the next action. Web: View Transitions as progressive enhancement; navigation works fully without them.
- **Verify:** open and close from several origins; go back; test without support.

## Interaction
- **Purpose:** make responses feel direct and invite exploration where the brief rewards it.
- **Helps:** manipulating objects, configuring, exploring data, playful briefs.
- **Hurts:** essentials discoverable only by accident or by play; pointer-only experiences.
- **Alternatives:** direct manipulation; conventional controls; both, with the conventional route always present.
- **Execution:** dragging and gestures have a single-pointer alternative and a visible control (SC 2.5.1 Pointer Gestures, Level A; SC 2.5.7 Dragging Movements, Level AA). Hover effects are mirrored for keyboard focus and touch, and nothing essential lives only in hover. Never replace or hide the native cursor. Playful discovery is a bonus layer, never the only path to essentials.
- **Verify:** complete the main task by keyboard alone, by touch alone, and with one pointer and no gestures.

## Immersive and 3D
- **Purpose:** let people explore a space or object when spatial understanding or atmosphere is the point.
- **Helps:** products whose form matters, spatial data, audiences who come to explore.
- **Hurts:** tasks, information needed quickly, low-powered devices, novelty standing in for content.
- **Alternatives:** a well-lit still or short loop; a few fixed views; a two-dimensional diagram.
- **Execution:** warrant it from the brief's subject and audience. Provide a static or simplified fallback with the same information, a loading state that keeps content usable, and a failure state when rendering is unavailable. Set a budget for asset size, time to interactive and frame rate on a mid-range device. Keep text and controls outside the rendered scene.
- **Verify:** load on a throttled profile; disable the renderer; confirm the fallback carries the meaning.

## Performance
- Animate properties the platform can composite cheaply (Web: `transform` and `opacity`) and stay within the frame budget of target devices.
- Pause work that is off screen, in a hidden tab or otherwise not visible.
- Measure loading of the main content, layout shift and long tasks on a throttled profile (Web: the browser's performance tools and field metrics). Unmeasured is Not verified.

## Reduced motion
- Keep the meaning: replace movement with a crossfade, a still keyframe or an instant change, and keep the feedback. Scroll stories become readable static sequences; 3D becomes a still with controls.
- Auto-moving content lasting more than five seconds needs a pause control, whatever the preference (SC 2.2.2, Level A).
- Verify with the preference turned on (Web: `prefers-reduced-motion`), not by reading code.
