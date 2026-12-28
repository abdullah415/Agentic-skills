# UI Source: existing

## Design.md path: existing design system

Case 3: use the existing system. Take colors, fonts, spacing, radius, shadows and motion from its theme. Derive unspecified values from the nearest token.

**A component** reuses or extends what is there before it adds a new one, and leaves the page around it alone.

**Build the new page WITHIN the system, at the bar.** A new page in an existing system is still a full professional product surface (the guide's bar, and `ui/implementation.md` Phase 0), never a bare form: as complete and considered as the pages already shipped, and visually consistent with them. Design first (compose the whole surface in the system's language), then integrate.

**Naming note:** use the project's own token names and the role each one really has. Only one of `primary` and `accent` exists → it is the brand accent. Both exist → they are different roles: see where the shipped components use each, and never swap them.

### DS1: Read the direction and the tokens

When present, read `design.md` in full, including character, build mandate, composition and component rules. Otherwise take direction from the named screens, components or closest shipped neighbors. Read the real theme values for light and dark. Where legacy inline values disagree, use the theme and report the difference.

### DS2: Confirm token coverage

Detect the platform and its styling/theme and light/dark systems. If the page needs a token that system does not have yet, add it in the system's language (derive from the nearest existing token, follow the existing direction), never a one off hardcoded value. Never silently overwrite an existing token; a genuine conflict → list it in the report, let the engineer decide.

### DS3: Implement

Run the implementation phases (`ui/implementation.md`): Phase 0 composes the full surface in the existing system, Phases 1 to 5 integrate it, Phase 6 audits the build against the bar.

---
