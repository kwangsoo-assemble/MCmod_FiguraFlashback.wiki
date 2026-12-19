# How it works

## 1. Replays keep the avatars worn while recording

When you open a replay recorded on an FSB server, every player wears the avatar they had while recording.
You no longer need `/figura netlock` and `/figura nonhost_load` by hand.

- While recording, the avatars of the loaded players go into the snapshot that Flashback writes every 5 minutes.
- Each avatar is written in full once, and after that only by hash.
- If someone uploads again during the recording, the new avatar is inserted at that moment.
  The replay switches avatars at the same point.
- Opening a replay locks network avatars right away, so old Main Cloud avatars never slip in.
- Seeking does not reload an avatar that is already on.
- Recorded avatars are also kept in `figura/cache/flashback/<hash>.nbt`.
  On the same PC, seeking anywhere finds them.
  On another PC, play the replay from the start once to fill them in.
- An avatar put on by hand (the core's wardrobe for other players, or `nonhost_load`) always wins.
  "Unselect" in that wardrobe brings back the recorded avatar.
- Replays recorded before this add-on have no avatar data.
  Only the lock applies, so use the wardrobe or `nonhost_load`.

Code: `AvatarRecording.java`, `AvatarReplay.java`, `AvatarData.java`, `AvatarPayload.java`, `mixin/FlashbackRecorderMixin.java`

## 2. Hidden players are not drawn at all

Flashback hides players marked "Hide During Export" only while it exports.
In the editor they still show as translucent ghosts when the recording player was a spectator or on the same team.
Figura world parts could even stay in exported videos.

This add-on cuts the render of hidden entities at the very start in replays.
The body, Figura parts (world parts included), name tag, shadow and held items all go at once.

- 26.4.1 build: `mixin/EntityRenderDispatcherMixin.java`, where 26.4.1 picks the entities to draw (`EntityRenderDispatcher.shouldRender`).
  No render state is made for a hidden player.
- 1.21.8 build: `mixin/LevelRendererMixin.java` (`LevelRenderer.renderEntity`).

## Putting avatars on other players

That is a feature of the core fork, not of this add-on.
Right-click a player with a debug stick to open a wardrobe for them.
It works outside replays too.
See the [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) README.
