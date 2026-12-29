### To be done until release

- [ ] Call does not cancel on receiver, when caller exits the room. AND IT SHOULD NOT. But let's change the icon. Cause current is misleading.
- [ ] Inite user card needs text and is not obvious

Low prio:

- [ ] what is up with Only one, as far as I can tell: updateNameSchema in server/src/schemas/users.ts. It's the only schema that uses .trim() and .transform(). it mutates not just validates. probably worth a comment.
- [ ] contacts shall refetch on app start up or with some staleness timer on foreground or tab change – to decide
- [ ] Call ended upon intentional leave
- [ ] Refactor: InviteModal writes to useRoomStore directly
      Currently InviteModal fires onUserInvited(contact) → InviteCard forwards it → OtherParty/Users write to the store. The callback's only job is writing to a global store that InviteModal could reach itself.
      Fix: after inviteToRoom resolves in InviteModal, call useRoomStore.setState(...) directly and onClose(). Drop onUserInvited prop from both InviteModal and InviteCard.
      Trade-off: InviteModal couples to useRoomStore — acceptable since it's not a shared component and is already tightly tied to the invite flow.
      Same files touched as the callId threading approach, but simpler result.

- [ ] VoipPush TurboModule
- [ ] iOS 60s ringing timeout (caller timeout already sends `call_cancelled`)
- [ ] Phone.app Recents polish (CallKit already reports)
- [ ] Calls tab: refetch GET /calls as the source of truth (fights persist; only pull-to-refresh should hit GET /calls)
- [ ] import data
- [ ] logout confirmation
- [ ] get rid of SocketId brand type
- [ ] better animation on name edit on web
- [ ] `autoCorrect={false}` on the email field in `mobile/src/screens/auth/EmailStep.tsx`. Pact sets it so the keyboard does not suggest corrections. Voice does not.

- [ ] (tentative) resend otp on web
- [ ] (maybe not needed) execCommand fallback for CopyCard and brave shields

### Toasts on Web

- [ ] account deletion confirmation
- [ ] name change confirmation

### Settings store on mobile

- [ ] Long-press-with-animation + settings store
- [ ] turn off logging
