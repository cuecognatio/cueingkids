# CueingKids.com

CueingKids is an early literacy web application built around Cued American English. The first kindergarten activities help children compare, blend, and segment sounds, connect them to print, and take turns cueing with a partner.

**Current stage:** The Lesson 4 interface is a review prototype with interactive sound counters, letter tiles, and an educator guide. Its character portrait represents the intended art direction. The next build is a web client that runs locally for hands-on testing with the existing 2D and 3D Cue Avatar work.

## Interface roadmap

| Phase | Build | Ready when |
| --- | --- | --- |
| 1. Local client | Turn Lesson 4 into a repeatable local session. Document one launch command and the localhost URL. Start with a small, reviewed set of words for sound counters, letter tiles, and partner practice. Keep test progress on the device and provide a reset. | A tester can open the app, complete the sample lesson, replay cue models, and start over without an account. |
| 2. Connect the avatars | Inventory the available 2D and 3D renderers and their asset and runtime requirements. Wire the 2D player into the first local lesson, then add 3D playback for the same reviewed cues. Add a local mode selector and a reviewed human cue reference for comparison. | The same lesson item can be replayed in both avatar modes. A reviewer can compare the handshape, placement or movement, mouthshape, and timing against the reference. |
| 3. Refine the interface | Make the child view warm and inviting with apricot, peach, cream, and sky surfaces. Use blue for actions and dark graphite for readable text. Refine the original 3D character toward a warm, expressive animated film look. Keep the face and cueing hand large, clear, and in frame on phones and tablets. | Children can find replay, select a response, and understand feedback. The lesson has usable touch and keyboard controls and can be followed without audio. Educator guidance has a clear entry point beside the child experience. |
| 4. Expand and review lessons | Exercise the three kindergarten activity types across the first 10 planned lessons. Keep cue reading, expressive practice, phoneme awareness, and print checks identifiable as separate learning objectives. Include a fresh example and an educator guide. | Reviewers can complete the activities with verified cue models and identify what each response demonstrates. |
| 5. Discuss public release | Review local findings, cue fidelity, accessibility, device behavior, and content readiness. Decide which lesson set is suitable for a classroom review and which build is ready for public release. | Record approval and choose a release date after review. Production publishing is a separate step. |

## Avatar integration notes

- Use the same reviewed pronunciation and cue sequence for both renderers. Confirm exactly which interfaces and assets can be reused before wiring them into the client.
- Start with fixed lesson words and reviewed cue sequences. This makes replay comparable across 2D, 3D, and human references and keeps lesson testing independent of speech recognition.
- Give both playback modes the same lesson controls for play and replay, with a slower review option where the renderer supports it.
- Track cue accuracy separately from visual polish. Review hand orientation, contact and movement, hand and lip visibility, and synchronization at normal and slower playback. Mark unreviewed demonstrations clearly for testers.
- Keep the before-launch workflow local. Use sample responses for testing and reserve public hosting, live learner accounts, and usage reporting for later release decisions.
