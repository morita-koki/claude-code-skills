---
name: swiftui-hig
description: Create production-quality SwiftUI views that follow Apple's Human Interface Guidelines (2026 Liquid Glass era). Use this skill whenever users want to build iOS, iPadOS, or macOS UI components, create new views, design app screens, implement Apple-standard interfaces, or need SwiftUI code that adheres to HIG principles for spacing, typography, colors, SF Symbols, and accessibility. Always use this skill for any SwiftUI view creation request, including games, even if the user doesn't explicitly mention "HIG" or "design guidelines."
---

# SwiftUI HIG

Create SwiftUI views that follow Apple's 2026 Human Interface Guidelines with Liquid Glass design language, proper spacing, typography, color systems, SF Symbols, and accessibility support.

## Overview

This skill helps you generate production-quality SwiftUI code for iOS, iPadOS, and macOS that adheres to Apple's design principles. Every view created follows the **four core HIG principles**:

1. **Clarity** - Interfaces are easily understood with readable text, clear icons, and purposeful adornments
2. **Deference** - Content takes center stage; UI elements support without competing for attention
3. **Depth** - Visual layers and realistic motion communicate hierarchy and vitality
4. **Consistency** - Familiar patterns, standards, and conventions across all Apple platforms

Every view created includes:

- **Liquid Glass aesthetics** - Translucency, depth, and fluid responsiveness (2026 design language)
- **Proper spacing and layout** using HIG-compliant 8pt grid system
- **System typography** with SF Pro fonts and Dynamic Type support (mandatory for accessibility)
- **Semantic colors** that adapt to light/dark mode and increased contrast modes
- **SF Symbols** for icons with proper sizing and rendering modes
- **Accessibility support** including VoiceOver labels, Dynamic Type, and high contrast
- **Platform-specific considerations** for iOS, iPadOS, and macOS differences

## When to Use This Skill

Use this skill when the user wants to:
- Create new SwiftUI views or screens for any Apple platform
- Build UI components for iOS, iPadOS, or macOS apps
- Design forms, lists, cards, buttons, or any interface elements
- Implement Apple-standard UI patterns
- Create game UI that integrates with platform features
- Adapt interfaces for iPad's larger display and multitasking
- Get SwiftUI code that looks and feels native with Liquid Glass aesthetics

## Workflow: Creating SwiftUI Views

### 1. Understanding Requirements

Start by clarifying what the user wants to build:
- **What type of view?** (screen, component, form, list, card, game UI, etc.)
- **What platform?** (iOS, iPadOS, macOS, or cross-platform)
- **What content?** (text, images, buttons, input fields, etc.)
- **Any specific functionality?** (navigation, data binding, user input, multitasking support, etc.)
- **iPad considerations?** (Split View, Slide Over, Apple Pencil support, keyboard shortcuts, etc.)
- **Game context?** (immersive full-screen, minimal UI, controller support, etc.)

If requirements are unclear, ask focused questions rather than making assumptions.

### 2. Applying HIG Principles

Every view you create must follow these core principles:

#### Spacing & Layout
- Use standard padding values: `.padding()` (16pt), `.padding(.horizontal)`, `.padding(.vertical)`
- Stack spacing: `.spacing(8)` for compact, `.spacing(16)` for comfortable, `.spacing(24)` for generous
- Section spacing: 32-44pt between major sections
- Minimum touch targets: 44x44pt for iOS, 28x28pt for macOS

#### Typography
Always use system font styles (SF Pro family) with **Dynamic Type support** (mandatory for accessibility):

```swift
.font(.largeTitle)      // Prominent titles (34pt default)
.font(.title)           // Section headers (28pt default)
.font(.title2)          // Subsection headers (22pt default)
.font(.title3)          // Group headers (20pt default)
.font(.headline)        // Emphasized text (17pt semibold)
.font(.body)            // Default body text (17pt regular)
.font(.callout)         // Secondary information (16pt)
.font(.subheadline)     // De-emphasized text (15pt)
.font(.footnote)        // Tertiary information (13pt)
.font(.caption)         // Minimal text (12pt)
.font(.caption2)        // Smallest text (11pt)
```

**Important**: SwiftUI automatically uses:
- **SF Pro Text** for 19pt and below (optimized for small sizes)
- **SF Pro Display** for 20pt and above (optimized for large sizes)

Use font weights purposefully:
- `.fontWeight(.bold)` for emphasis
- `.fontWeight(.semibold)` for moderate emphasis (used in .headline)
- `.fontWeight(.medium)` for subtle emphasis
- Default (regular) for body text

**Never hardcode font sizes** - always use system text styles to ensure Dynamic Type support, which allows users to scale text system-wide for accessibility.

#### Color System
Always use semantic colors that adapt to light/dark mode, increased contrast, and user preferences:

```swift
// Text colors
.foregroundStyle(.primary)      // Main text (black/white)
.foregroundStyle(.secondary)    // Secondary text (60% opacity)
.foregroundStyle(.tertiary)     // Disabled/placeholder text (30% opacity)

// Background colors (Liquid Glass)
Color(.systemBackground)         // Primary background
Color(.secondarySystemBackground) // Cards, grouped content
Color(.tertiarySystemBackground)  // Tertiary backgrounds

// Accent colors
.tint(.blue)                    // System blue (default)
Color.accentColor               // User's accent color

// Semantic colors
Color(.systemRed)               // Destructive actions, errors
Color(.systemGreen)             // Positive, success, confirmation
Color(.systemYellow)            // Warning, caution
Color(.systemOrange)            // Less severe warnings
Color(.systemBlue)              // Primary actions, links
```

**Color Best Practices (2026 HIG)**:
- **Never use the same color for different meanings** - Color conveys specific intent
- **Limit brand colors to interactive elements** - Trains users to recognize clickable items
- **Never use hardcoded RGB values** - Use semantic colors for automatic adaptation
- **Test in all modes** - Light, dark, increased contrast, reduce transparency

#### SF Symbols
Use SF Symbols for all icons:
```swift
Image(systemName: "star.fill")
    .imageScale(.medium)        // .small, .medium, .large
    .symbolRenderingMode(.hierarchical) // or .monochrome, .multicolor, .palette
```

Common symbols:
- Navigation: `chevron.left`, `chevron.right`, `arrow.left`, `arrow.right`
- Actions: `plus`, `minus`, `trash`, `square.and.arrow.up`, `pencil`
- Status: `checkmark`, `xmark`, `exclamationmark.triangle`, `info.circle`
- Content: `photo`, `doc`, `folder`, `person`, `star`, `heart`

#### Accessibility
Every view must include:
```swift
// VoiceOver labels
.accessibilityLabel("Descriptive label")

// Hints for interactive elements
.accessibilityHint("Double tap to perform action")

// Group related elements
.accessibilityElement(children: .combine)

// Dynamic Type support (automatic with system fonts)
```

### 3. Generating SwiftUI Code

Structure your code following these patterns:

**Simple View:**
```swift
struct ContentView: View {
    var body: some View {
        VStack(spacing: 16) {
            Text("Hello, World!")
                .font(.largeTitle)
                .fontWeight(.bold)

            Text("Welcome to SwiftUI")
                .font(.body)
                .foregroundStyle(.secondary)
        }
        .padding()
    }
}
```

**Form/List:**
```swift
struct SettingsView: View {
    @State private var isEnabled = false

    var body: some View {
        Form {
            Section {
                Toggle("Enable Feature", isOn: $isEnabled)
            } header: {
                Text("Options")
            } footer: {
                Text("This enables the feature")
                    .font(.footnote)
            }
        }
        .navigationTitle("Settings")
    }
}
```

**Card/Component:**
```swift
struct CardView: View {
    let title: String
    let subtitle: String

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(title)
                .font(.headline)

            Text(subtitle)
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
        .padding()
        .background(Color(.secondarySystemBackground))
        .clipShape(RoundedRectangle(cornerRadius: 12))
    }
}
```

### 4. Platform-Specific Considerations

#### iOS Considerations

**Display Characteristics:**
- Medium-size, high-resolution display
- Viewing distance: 30cm to 60cm (about 1-2 feet)
- Frequently switched between landscape and portrait orientations
- Users hold device in one or both hands

**Navigation:**
- Use `NavigationStack` with `.navigationTitle()` and `.navigationBarTitleDisplayMode()`
- Support one-handed operation for smaller devices
- Consider cellular connectivity constraints

**Control Placement:**
- Place controls in middle or bottom of display for easy reach
- Support swipe to navigate back
- Enable swipe actions in list rows

**Touch Targets:**
- Minimum: 44x44pt for all interactive elements
- Test with fingers, not mouse/trackpad
- Ensure comfortable reach with typical hand positions

**Device Intimacy:**
- iOS devices are personal and always with the user
- Design for quick, frequent interactions (1-2 minutes) and extended sessions (1+ hours)
- Users frequently have multiple apps open and switch between them

**Platform Features:**
- Seamlessly adapt to Dark Mode, Dynamic Type, device orientation
- Integrate biometric authentication, location services, payments (with permission)
- Minimize modal interfaces and full-screen transitions

#### iPadOS Considerations (2026 HIG)

**Display Characteristics:**
- Large, high-resolution display
- Viewing distance: Typically within 3 feet (about 1 meter)
- Device can be held, placed on surface, or on a stand
- Viewing distance varies based on positioning

**Input Modes:**
- Multi-Touch gestures (primary)
- Physical keyboard and trackpad
- Apple Pencil
- Multiple input modes often combined

**Content Strategy:**
- Elevate content people care about
- Minimize modal interfaces and full-screen transitions
- Position controls for easy reach without obscuring content
- Use viewing distance and input mode to determine content size/density

**Multitasking Support:**
```swift
// Adapt to size classes for Split View and Slide Over
@Environment(\.horizontalSizeClass) var horizontalSizeClass

var body: some View {
    if horizontalSizeClass == .compact {
        CompactLayout()  // Slide Over or small Split View
    } else {
        RegularLayout()  // Full screen or large Split View
    }
}
```

**Larger Display:**
- Use `NavigationSplitView` for sidebar + detail layouts
- Increase content density while maintaining readability
- Leverage extra space for additional context, not just bigger elements

**Apple Pencil:**
- Support precise input for drawing, annotations, or selection
- Provide palm rejection
- Consider Scribble for text input

**Keyboard Support:**
- Add keyboard shortcuts for common actions
- Support external keyboard navigation
- Show keyboard shortcut overlay with Cmd key hold

**Popovers:**
```swift
.popover(isPresented: $showPopover) {
    DetailView()
        .frame(width: 320, height: 400)
}
```

#### macOS Considerations

**Navigation:**
- Prefer `TabView` or `NavigationSplitView` over navigation stacks
- Use sidebar patterns for content organization

**Click Targets:**
- Minimum: 28x28pt (smaller than iOS)
- Optimize for mouse precision

**Window Management:**
- Support resizable windows
- Adapt layout for various window sizes

**Keyboard-First:**
- Full keyboard navigation support
- Comprehensive keyboard shortcuts

#### Cross-Platform Code

```swift
#if os(iOS)
    .listStyle(.insetGrouped)
    .navigationBarTitleDisplayMode(.large)
#elseif os(macOS)
    .listStyle(.sidebar)
    .frame(minWidth: 600, minHeight: 400)
#endif
```

### 5. Game Design Considerations (New in 2026 HIG)

When creating UI for games on Apple platforms, balance immersion with platform integration:

#### Quick Start Guidelines

**Let people play immediately:**
- Include maximum playable content in initial download
- Keep download time under 30 minutes
- Download additional content in the background

**Provide great defaults:**
- Auto-detect device resolution for optimal graphics
- Recognize paired accessories and game controllers automatically
- Respect accessibility settings
- Support platform's default interaction methods

**Defer requests until the right time:**
- Don't bombard players with permission requests before gameplay
- Integrate permission requests into relevant scenarios
- Wait for quality time before requesting ratings/reviews

#### Text and Controls

**Legibility requirements:**
- Text must contrast well with background
- Use minimum platform text sizes
- Support Dynamic Type for menus and dialogue

**Button sizing (critical):**
- iOS/iPadOS: Minimum 44x44pt for touch
- macOS: Minimum 28x28pt for mouse/trackpad
- Ensure buttons aren't too close together

#### Immersive Experiences
- **Full-screen mode** - Hide system UI for distraction-free play
- **Minimal UI** - Only show essential game controls; fade during active play
- **Custom styling** - Games can use custom fonts and colors matching game aesthetic
- **Adapt to aspect ratios** - Support 16:10, 19.5:9, 4:3, etc.

#### Platform Integration
- **Game Center** - Integrate for progress tracking, achievements, leaderboards, multiplayer
- **iCloud** - Save game state for cross-device play
- **Haptics** - Use Core Haptics for custom tactile feedback
- **Spatial Audio** - Multichannel audio for immersive soundscapes
- **Pause menu** - Use standard iOS/iPadOS patterns (sheets, popovers)

#### Controls
- **Touch (iOS/iPadOS)** - Direct manipulation preferred; virtual controls on top of content
- **Game controller** - Support MFi controllers (all platforms except watchOS), but offer alternatives
- **Keyboard/Mouse** - Essential for Mac; WASD movement, mouse camera control
- **Apple Pencil (iPadOS)** - Support for games requiring precision input

#### Accessibility (Mandatory)
- **Visual** - Colorblind modes, high contrast, motion reduction
- **Audio** - Subtitles, visual indicators for audio cues, mono audio option
- **Motor** - Adjustable difficulty, customizable controls, aim assist, hold vs toggle options
- **Customization** - Let players personalize text size, control mapping, motion intensity, sound balance

#### UI Patterns for Games
```swift
struct GameMenuView: View {
    var body: some View {
        VStack(spacing: 24) {
            // Game logo/title
            Image("game-logo")
                .resizable()
                .scaledToFit()
                .frame(height: 120)

            // Menu buttons - can use custom styling
            VStack(spacing: 16) {
                Button("Play") { }
                    .buttonStyle(.borderedProminent)
                    .controlSize(.large)

                Button("Settings") { }
                    .buttonStyle(.bordered)

                Button("Leaderboard") { }
                    .buttonStyle(.bordered)
            }
            .frame(maxWidth: 280)
        }
        .frame(maxWidth: .infinity, maxHeight: .infinity)
        .background(.black)  // Games can use custom backgrounds
    }
}
```

**Game UI Best Practices**:
- Use SwiftUI for menus, HUDs, and overlays
- Keep gameplay UI minimal and unobtrusive
- Respect system features (Control Center, notifications) even in full-screen
- Provide accessibility for all non-gameplay UI

## Code Output Format

Always provide code with explanations in this format:

````markdown
## [View Name]

[1-2 sentence description of what this view does]

### Design Rationale

- **Layout**: [Explain spacing, stack choices, alignment]
- **Typography**: [Explain font choices]
- **Colors**: [Explain color choices and semantic meaning]
- **Accessibility**: [Explain accessibility features included]

### SwiftUI Code

```swift
[Full SwiftUI code here]
```

### Usage Example

```swift
[Example of how to use this view]
```
````

## HIG Reference

For detailed HIG specifications, read the reference file when needed:

```
Read references/hig-specs.md
```

This contains comprehensive guidelines for:
- Detailed spacing specifications
- Typography scale and usage
- Complete color system reference
- SF Symbols catalog and usage patterns
- Accessibility requirements
- Platform-specific patterns and differences

## Resources

### references/
- `hig-specs.md` - Comprehensive HIG specifications and guidelines

### assets/
- SwiftUI templates and boilerplate code (if needed in future)

---

**Remember**: The goal is to create views that feel native to Apple platforms. When in doubt, prioritize simplicity and system conventions over custom designs.
