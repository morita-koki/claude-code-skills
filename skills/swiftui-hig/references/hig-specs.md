# Apple Human Interface Guidelines - Detailed Specifications (2026)

Comprehensive reference for SwiftUI implementation of Apple's HIG principles, updated for the Liquid Glass era.

## Table of Contents

1. [2026 HIG Updates](#2026-hig-updates)
2. [Core Design Principles](#core-design-principles)
3. [Spacing & Layout](#spacing--layout)
4. [Typography System](#typography-system)
5. [Color System](#color-system)
6. [SF Symbols](#sf-symbols)
7. [Accessibility](#accessibility)
8. [Platform-Specific Patterns](#platform-specific-patterns)
9. [iPadOS-Specific Guidelines](#ipados-specific-guidelines)
10. [Game Design Guidelines](#game-design-guidelines)

---

## 2026 HIG Updates

### Liquid Glass Design Language

Apple introduced the **Liquid Glass** visual design system in 2026, marking the most significant visual redesign since 2013. Key characteristics:

- **Translucency**: Layered materials with depth and blur effects
- **Depth**: Visual hierarchy through elevation and shadows
- **Fluid responsiveness**: Smooth transitions and animations
- **Platform consistency**: Unified aesthetics across iOS 26, iPadOS 26, macOS 26, watchOS 26, and tvOS 26

**SwiftUI Implementation:**
```swift
// Liquid Glass effect for cards
.background(.regularMaterial)  // or .thinMaterial, .ultraThinMaterial
.background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: 12))
```

### New HIG Pages (2026)

- **Designing for Games**: Guidelines for game UI and integration with platform features
- **visionOS Spatial Computing**: 3D interface guidelines (for future Vision Pro support)
- **Control Center Extensions**: Custom controls for quick access
- **AI-Powered Features**: Guidelines for integrating machine learning features

---

## Core Design Principles

The HIG is governed by **four fundamental principles** that guide all design decisions:

### 1. Clarity

**Goal**: Make interfaces easily understood

- Text is readable at all sizes (Dynamic Type required)
- Icons and symbols are clear and recognizable
- Adornments are purposeful and meaningful
- Functionality is obvious from design

**Example:**
```swift
// Clear button with obvious action
Button("Delete Account", role: .destructive) {
    // Action
}
.buttonStyle(.borderedProminent)
```

### 2. Deference

**Goal**: Content takes center stage; UI supports without competing

- Content fills the screen
- UI elements recede when not in use
- Translucency hints at more content
- Full-screen experiences minimize UI

**Example:**
```swift
// Reading view with minimal UI
ScrollView {
    Text(article)
        .font(.body)
}
.navigationBarTitleDisplayMode(.inline)  // Minimal header
.toolbar(.hidden, for: .navigationBar)   // Hide when scrolling
```

### 3. Depth

**Goal**: Use visual layers to communicate hierarchy and vitality

- Distinct layers create hierarchy
- Realistic motion provides vitality
- Parallax effects show depth
- Shadows and elevation indicate importance

**Example:**
```swift
// Card with depth
VStack {
    // Content
}
.background(.regularMaterial)
.clipShape(RoundedRectangle(cornerRadius: 12))
.shadow(color: .black.opacity(0.1), radius: 10, y: 4)
```

### 4. Consistency

**Goal**: Maintain familiar patterns across all Apple platforms

- Standard controls work predictably
- Platform conventions are respected
- Gestures behave consistently
- Terminology is familiar

**Example:**
```swift
// Standard SwiftUI components = automatic consistency
Form {
    Toggle("Enable", isOn: $isEnabled)
    Picker("Theme", selection: $theme) {
        // Options
    }
}
```

---

## Spacing & Layout

### Standard Spacing Values

Apple uses an 8-point grid system as the foundation for spacing:

**Base unit: 8pt**

| Multiplier | Value | Usage |
|-----------|-------|-------|
| 0.5x | 4pt | Very tight spacing, icon-to-text gaps |
| 1x | 8pt | Compact spacing, related elements |
| 2x | 16pt | Standard padding (`.padding()`) |
| 3x | 24pt | Generous spacing between groups |
| 4x | 32pt | Section spacing |
| 5x | 40pt | Large section breaks |
| 6x | 48pt | Major layout divisions |

### SwiftUI Spacing Modifiers

```swift
// Padding
.padding()              // 16pt all sides
.padding(.horizontal)   // 16pt left/right
.padding(.vertical)     // 16pt top/bottom
.padding(.leading)      // 16pt left (respects RTL)
.padding(.trailing)     // 16pt right (respects RTL)
.padding(8)             // Custom padding

// Stack spacing
VStack(spacing: 8)      // Compact
VStack(spacing: 16)     // Comfortable (default)
VStack(spacing: 24)     // Generous
```

### Touch Targets

**iOS:**
- Minimum: 44x44pt
- Recommended: 44x44pt or larger
- Use `.frame(minWidth: 44, minHeight: 44)` for custom buttons

**macOS:**
- Minimum: 28x28pt
- Recommended: 32x32pt for primary actions
- Smaller targets acceptable for dense interfaces

### Layout Margins

**iOS Safe Areas:**
```swift
// Respect safe areas (default)
.padding()

// Ignore safe areas when needed
.ignoresSafeArea()
.ignoresSafeArea(.keyboard)
```

**List/Form Insets:**
```swift
// iOS default list insets: 16pt horizontal
List {
    // Content automatically inset
}

// Custom insets
.listRowInsets(EdgeInsets(top: 8, leading: 20, bottom: 8, trailing: 20))
```

---

## Typography System

### SF Pro Font Family

Apple's system font family automatically optimizes for different sizes:

- **SF Pro Text**: Used for 19pt and below
  - Wider letter spacing for better legibility at small sizes
  - Slightly heavier strokes to maintain readability
  - Optimized for body text and UI labels

- **SF Pro Display**: Used for 20pt and above
  - Tighter spacing for elegant appearance at large sizes
  - More refined strokes appropriate for headlines
  - Optimized for titles and prominent text

**SwiftUI automatically selects the correct variant** when you use system text styles - you don't need to specify SF Pro Text vs Display manually.

### Dynamic Type Scale

iOS/macOS provide 11 text styles that **scale automatically with user preferences** (mandatory for accessibility):

| Style | Default Size (iOS) | SF Pro Variant | Weight | Usage |
|-------|-------------------|----------------|--------|-------|
| `.largeTitle` | 34pt | Display | Regular | Large prominent titles |
| `.title` | 28pt | Display | Regular | Primary section headers |
| `.title2` | 22pt | Display | Regular | Secondary section headers |
| `.title3` | 20pt | Display | Regular | Tertiary headers |
| `.headline` | 17pt | Text | Semibold | Emphasized content, list titles |
| `.body` | 17pt | Text | Regular | Primary body text |
| `.callout` | 16pt | Text | Regular | Secondary content |
| `.subheadline` | 15pt | Text | Regular | De-emphasized labels |
| `.footnote` | 13pt | Text | Regular | Explanatory text, timestamps |
| `.caption` | 12pt | Text | Regular | Image captions, minor details |
| `.caption2` | 11pt | Text | Regular | Smallest text, legal |

### Dynamic Type Requirements (2026 HIG)

**Supporting Dynamic Type is mandatory**, not optional. Users with visual impairments rely on text scaling to use applications that would otherwise be illegible.

**Accessibility Sizes:**
- Default sizes (XS, S, M, L, XL, XXL, XXXL)
- Accessibility sizes (AX1, AX2, AX3, AX4, AX5)

**Testing:**
```swift
#if DEBUG
.environment(\.sizeCategory, .accessibilityExtraExtraExtraLarge)
#endif
```

**Handling extreme sizes:**
```swift
@Environment(\.dynamicTypeSize) var dynamicTypeSize

var body: some View {
    if dynamicTypeSize >= .accessibility1 {
        VStack {  // Vertical layout for large text
            Text("Label")
            Text("Value")
        }
    } else {
        HStack {  // Horizontal layout for normal text
            Text("Label")
            Spacer()
            Text("Value")
        }
    }
}
```

### Font Weights

```swift
.fontWeight(.ultraLight)  // 100
.fontWeight(.thin)        // 200
.fontWeight(.light)       // 300
.fontWeight(.regular)     // 400 (default)
.fontWeight(.medium)      // 500
.fontWeight(.semibold)    // 600
.fontWeight(.bold)        // 700
.fontWeight(.heavy)       // 800
.fontWeight(.black)       // 900
```

### Apple Typeface Families

**San Francisco (SF):**
- Sans serif typeface family
- Variants: SF Pro, SF Compact, SF Arabic, SF Armenian, SF Georgian, SF Hebrew, SF Mono
- Available in rounded variants for soft/rounded UI elements
- Supports extensive weights (Ultralight to Black) and widths (Condensed to Expanded)

**New York (NY):**
- Serif typeface family
- Works well standalone or alongside SF fonts
- Available for download at [Apple Fonts](https://developer.apple.com/fonts/)

**Variable Font Format:**
- Combines different font styles in one file
- Supports interpolation between styles
- **Dynamic optical sizes**: System automatically interpolates each glyph to adapt to point size
- Merges discrete optical sizes (Text and Display) into continuous design
- No need to manually choose optical sizes unless design tool lacks support

**Weight Matching:**
- SF Symbols use equivalent weights to SF fonts
- Achieve precise weight matching between symbols and text
- Works at all sizes and styles automatically

### Text Styles and Symbolic Traits

**Text Styles:**
- System-defined combinations of font weight, point size, and leading
- Form a typographic hierarchy
- Automatically scale with Dynamic Type
- Examples: `.largeTitle`, `.body`, `.caption`

**Symbolic Traits:**
Modify text styles while maintaining hierarchy:

```swift
// Bold trait - adds weight for emphasis
Text("Important")
    .font(.body)
    .fontWeight(.bold)

// Loose leading - more space between lines (wide columns, long passages)
Text("Long passage...")
    .font(.body)
    // System handles leading automatically

// Tight leading - less space (constrained height, list rows)
// Use .lineSpacing(-N) when absolutely necessary
```

**Leading adjustments:**
- **Loose leading**: Improves readability in wide columns or long passages
- **Tight leading**: Conserves space in height-constrained areas (list rows)
- Use sparingly - system defaults are optimal for most cases

### Typography Best Practices

1. **Never hardcode font sizes** - Always use system text styles
2. **Avoid light weights** - Prefer Regular, Medium, Semibold, Bold; avoid Ultralight, Thin, Light
3. **Test with Dynamic Type** - Ensure layouts work at all accessibility sizes (AX1-AX5)
4. **Minimize typefaces** - Too many typefaces obscure hierarchy and hinder readability
5. **Prioritize important content** - Not all content needs to scale equally with text size changes
6. **Test legibility** - Various viewing distances, lighting conditions, platforms
7. **Limit font variations** - Use 2-3 text styles max per screen
8. **Hierarchy through size and weight** - Not color alone
9. **Custom fonts must support Dynamic Type** - Implement same behaviors as system fonts

### Text Modifiers

```swift
Text("Hello")
    .font(.title)
    .fontWeight(.bold)
    .foregroundStyle(.primary)
    .multilineTextAlignment(.leading)
    .lineLimit(2)
    .truncationMode(.tail)
    .minimumScaleFactor(0.5)  // Shrink text if needed
```

---

## Color System

### Color Best Practices (2026 Update)

**Avoid using the same color for different meanings:**
- Use color consistently throughout your interface
- If brand color indicates interactivity, don't use same color for non-interactive text
- Each color should have a single, clear purpose

**Provide variants for all contexts:**
- Light appearance
- Dark appearance
- Increased Contrast (light)
- Increased Contrast (dark)
- Even single-appearance apps need light/dark variants for Liquid Glass adaptivity

**Color Spaces:**
- **sRGB**: Standard RGB color space (default)
- **Display P3**: Wide color gamut (supported on newer devices)
- System colors automatically adapt between color spaces

**Testing requirements:**
- Test under various lighting conditions (bright sun, dim light)
- Test on different devices (colors vary by display)
- Test in all appearance modes
- Verify sufficient contrast ratios (4.5:1 for text, 3:1 for UI elements)

### Semantic Colors

Apple's semantic colors automatically adapt to light/dark mode and accessibility settings.

#### Text Colors

```swift
.foregroundStyle(.primary)      // Black (light) / White (dark)
.foregroundStyle(.secondary)    // Gray 60% opacity
.foregroundStyle(.tertiary)     // Gray 30% opacity
.foregroundStyle(.quaternary)   // Gray 18% opacity (rare)
```

#### Background Colors

```swift
Color(.systemBackground)              // White / Black
Color(.secondarySystemBackground)     // Light gray / Dark gray
Color(.tertiarySystemBackground)      // Lighter gray / Darker gray

// Grouped backgrounds (for grouped lists)
Color(.systemGroupedBackground)
Color(.secondarySystemGroupedBackground)
Color(.tertiarySystemGroupedBackground)
```

#### UI Element Colors

```swift
Color(.label)                    // Primary text
Color(.secondaryLabel)           // Secondary text
Color(.tertiaryLabel)            // Tertiary text
Color(.quaternaryLabel)          // Quaternary text (rare)

Color(.separator)                // Separator lines
Color(.opaqueSeparator)          // Separator (no transparency)

Color(.link)                     // Links
```

#### System Colors

```swift
Color(.systemRed)         // Destructive, errors
Color(.systemOrange)      // Warnings (less severe)
Color(.systemYellow)      // Caution, alerts
Color(.systemGreen)       // Success, confirmation
Color(.systemBlue)        // Primary actions, links
Color(.systemIndigo)
Color(.systemPurple)
Color(.systemPink)
Color(.systemTeal)
Color(.systemMint)
Color(.systemCyan)
Color(.systemBrown)
Color(.systemGray)
```

#### Fill Colors

For overlays and subtle backgrounds:

```swift
Color(.systemFill)           // 20% opacity
Color(.secondarySystemFill)  // 16% opacity
Color(.tertiarySystemFill)   // 12% opacity
Color(.quaternarySystemFill) // 8% opacity
```

### Color Usage Guidelines

1. **Prefer semantic colors** - They adapt automatically
2. **Use system colors for meaning** - Red = destructive, green = positive
3. **Avoid hardcoded RGB** - Unless brand colors are required
4. **Test in both modes** - Ensure readability in light and dark
5. **Maintain contrast ratios** - 4.5:1 minimum for text

---

## SF Symbols

### Symbol Scales

```swift
Image(systemName: "star.fill")
    .imageScale(.small)    // ~13pt
    .imageScale(.medium)   // ~17pt (default)
    .imageScale(.large)    // ~22pt
```

### Rendering Modes

```swift
.symbolRenderingMode(.monochrome)     // Single color (inherits foreground)
.symbolRenderingMode(.hierarchical)   // Multiple opacity levels
.symbolRenderingMode(.palette)        // Multiple colors (specify colors)
.symbolRenderingMode(.multicolor)     // Full color (if symbol supports it)
```

#### Palette Example

```swift
Image(systemName: "person.crop.circle.badge.checkmark")
    .symbolRenderingMode(.palette)
    .foregroundStyle(.blue, .green)  // Primary, secondary colors
```

### Common Symbol Categories

**Navigation:**
- `chevron.left`, `chevron.right`, `chevron.up`, `chevron.down`
- `arrow.left`, `arrow.right`, `arrow.up`, `arrow.down`
- `arrow.backward`, `arrow.forward`

**Actions:**
- `plus`, `minus`, `multiply`, `divide`
- `trash`, `trash.fill`
- `pencil`, `pencil.circle`
- `square.and.arrow.up` (share)
- `square.and.arrow.down` (download)
- `paperplane`, `paperplane.fill` (send)

**Status:**
- `checkmark`, `checkmark.circle`, `checkmark.circle.fill`
- `xmark`, `xmark.circle`, `xmark.circle.fill`
- `exclamationmark.triangle`, `exclamationmark.triangle.fill`
- `info.circle`, `info.circle.fill`
- `questionmark.circle`, `questionmark.circle.fill`

**Content:**
- `photo`, `photo.fill`
- `doc`, `doc.fill`, `doc.text`
- `folder`, `folder.fill`
- `person`, `person.fill`, `person.circle`
- `star`, `star.fill`
- `heart`, `heart.fill`
- `bell`, `bell.fill`
- `envelope`, `envelope.fill`

**Media:**
- `play`, `play.fill`, `play.circle`
- `pause`, `pause.fill`, `pause.circle`
- `stop`, `stop.fill`
- `speaker.wave.2`, `speaker.slash`

### Symbol Weights

SF Symbols automatically match the weight of adjacent text, ensuring visual harmony:

**Automatic Weight Matching:**
```swift
HStack {
    Image(systemName: "star.fill")
    Text("Favorites")
}
.font(.headline)  // Both symbol and text use semibold weight
.fontWeight(.bold)  // Both become bold
```

**Available Weights:**
- Ultralight, Thin, Light, Regular, Medium, Semibold, Bold, Heavy, Black
- Same weights as SF fonts for perfect alignment
- Symbol weight updates automatically with text weight changes

**Size Alignment:**
- Symbols align with text baseline and cap height
- Scale proportionally with text size
- Work seamlessly with Dynamic Type

**Best Practices:**
- Let symbols inherit weight from text style (automatic)
- Only set explicit weight when symbol appears without text
- Test weight matching at all Dynamic Type sizes

---

## Accessibility

### VoiceOver

Every interactive element needs accessibility labels:

```swift
Button(action: { }) {
    Image(systemName: "trash")
}
.accessibilityLabel("Delete")
.accessibilityHint("Double tap to delete this item")
```

#### Accessibility Modifiers

```swift
// Labels (what it is)
.accessibilityLabel("Profile photo")

// Hints (what it does)
.accessibilityHint("Double tap to change your profile photo")

// Values (current state)
.accessibilityValue("80 percent complete")

// Traits (type of element)
.accessibilityAddTraits(.isButton)
.accessibilityRemoveTraits(.isImage)

// Grouping
.accessibilityElement(children: .combine)
.accessibilityElement(children: .contain)
.accessibilityElement(children: .ignore)

// Hide decorative elements
.accessibilityHidden(true)
```

### Dynamic Type

SwiftUI fonts automatically support Dynamic Type, but test at all sizes:

**Accessibility Sizes:**
- AX1 (Extra Large)
- AX2 (Extra Extra Large)
- AX3 (Extra Extra Extra Large)
- AX4 (Extra Extra Extra Extra Large)
- AX5 (Extra Extra Extra Extra Extra Large)

**Testing:**
```swift
#if DEBUG
.environment(\.sizeCategory, .accessibilityExtraExtraExtraLarge)
#endif
```

### Color Contrast

Ensure minimum contrast ratios:
- **Normal text**: 4.5:1
- **Large text (18pt+)**: 3:1
- **UI elements**: 3:1

Test with:
- Light mode
- Dark mode
- Increased Contrast enabled
- Reduce Transparency enabled

### Reduce Motion

Respect motion preferences:

```swift
@Environment(\.accessibilityReduceMotion) var reduceMotion

var body: some View {
    if reduceMotion {
        // Simple transition
    } else {
        // Animated transition
    }
}
```

---

## Platform-Specific Patterns

### iOS Patterns

#### Navigation

```swift
NavigationStack {
    List {
        // Content
    }
    .navigationTitle("Title")
    .navigationBarTitleDisplayMode(.large)  // or .inline, .automatic
    .toolbar {
        ToolbarItem(placement: .navigationBarTrailing) {
            Button("Done") { }
        }
    }
}
```

#### Lists

```swift
List {
    Section("Header") {
        ForEach(items) { item in
            Text(item.name)
        }
    } footer: {
        Text("Footer text")
    }
}
.listStyle(.insetGrouped)  // or .grouped, .plain, .sidebar
```

#### Sheets and Popovers

```swift
.sheet(isPresented: $showSheet) {
    DetailView()
        .presentationDetents([.medium, .large])
}

.popover(isPresented: $showPopover) {
    MenuView()
}
```

### macOS Patterns

#### Window Management

```swift
WindowGroup {
    ContentView()
}
.defaultSize(width: 800, height: 600)
.windowStyle(.hiddenTitleBar)
```

#### Sidebars

```swift
NavigationSplitView {
    Sidebar()
} detail: {
    DetailView()
}
.navigationSplitViewStyle(.balanced)
```

#### Menus

```swift
.contextMenu {
    Button("Copy") { }
    Button("Paste") { }
    Divider()
    Button("Delete", role: .destructive) { }
}
```

### Cross-Platform Considerations

```swift
#if os(iOS)
    .listStyle(.insetGrouped)
#elseif os(macOS)
    .listStyle(.sidebar)
#endif
```

#### Conditional Modifiers

```swift
.frame(
    maxWidth: .infinity,
    maxHeight: {
        #if os(iOS)
        return .infinity
        #else
        return 600
        #endif
    }()
)
```

---

## Component Patterns

### Buttons

```swift
// Primary button
Button("Continue") { }
    .buttonStyle(.borderedProminent)
    .controlSize(.large)

// Secondary button
Button("Cancel") { }
    .buttonStyle(.bordered)

// Borderless button
Button("Skip") { }
    .buttonStyle(.borderless)

// Destructive button
Button("Delete", role: .destructive) { }
    .buttonStyle(.borderedProminent)
```

### Text Fields

```swift
TextField("Email", text: $email)
    .textFieldStyle(.roundedBorder)  // iOS
    .textContentType(.emailAddress)
    .keyboardType(.emailAddress)
    .autocapitalization(.none)

SecureField("Password", text: $password)
    .textFieldStyle(.roundedBorder)
    .textContentType(.password)
```

### Pickers

```swift
Picker("Theme", selection: $theme) {
    Text("Light").tag(Theme.light)
    Text("Dark").tag(Theme.dark)
    Text("Auto").tag(Theme.auto)
}
.pickerStyle(.segmented)  // or .menu, .wheel, .inline
```

### Toggles

```swift
Toggle("Enable notifications", isOn: $isEnabled)
    .toggleStyle(.switch)  // iOS default
```

---

## Best Practices Summary

1. **Always use system fonts** - Never hardcode font sizes
2. **Always use semantic colors** - Ensure dark mode support
3. **Always use SF Symbols** - Consistent with system
4. **Always add accessibility** - Labels, hints, traits
5. **Test on both platforms** - iOS and macOS differences
6. **Test Dynamic Type** - All accessibility sizes
7. **Test dark mode** - Ensure readability
8. **Follow spacing grid** - 8pt base unit
9. **Maintain touch targets** - 44x44pt minimum (iOS)
10. **Prioritize simplicity** - System conventions over custom designs

---

## iPadOS-Specific Guidelines

iPadOS extends iOS patterns while introducing capabilities unique to iPad's larger display, multitasking features, and advanced input methods.

### Multitasking

iPadOS supports multiple apps on screen simultaneously through Split View, Slide Over, and Picture-in-Picture.

#### Adaptive Layouts

Apps must adapt to different size classes:

```swift
@Environment(\.horizontalSizeClass) var horizontalSizeClass
@Environment(\.verticalSizeClass) var verticalSizeClass

var body: some View {
    if horizontalSizeClass == .compact {
        // Compact width (Slide Over, small Split View, iPhone)
        CompactLayout()
    } else {
        // Regular width (full screen iPad, large Split View)
        RegularLayout()
    }
}
```

**Size Class Combinations:**
- **Compact width + Regular height**: Slide Over, small Split View (1/3 screen)
- **Regular width + Regular height**: Full screen, large Split View (1/2 or 2/3 screen)
- **Compact width + Compact height**: Landscape iPhone

#### NavigationSplitView

Use `NavigationSplitView` for sidebar-based navigation on iPad:

```swift
NavigationSplitView {
    // Sidebar
    List(items) { item in
        NavigationLink(item.name, value: item)
    }
    .navigationTitle("Items")
} detail: {
    // Detail view
    if let selectedItem {
        ItemDetailView(item: selectedItem)
    } else {
        ContentUnavailableView("Select an item", systemImage: "sidebar.left")
    }
}
```

### Apple Pencil Support

When Apple Pencil interaction is central to your app:

#### Precision Input

```swift
// Detect Apple Pencil vs finger
Canvas { context, size in
    // Drawing canvas
}
.gesture(
    DragGesture(minimumDistance: 0)
        .onChanged { value in
            // Check for Apple Pencil
            if value.location == value.startLocation {
                // Likely Apple Pencil (precise)
            }
        }
)
```

#### Scribble Support

Enable Scribble for text input:

```swift
TextField("Enter text", text: $text)
    // Automatically supports Scribble
```

**Best Practices:**
- Provide large drawing areas (utilize full screen when appropriate)
- Support palm rejection
- Offer undo/redo functionality
- Consider double-tap gestures on Apple Pencil (2nd generation)

### Keyboard Support

iPadOS users often use external keyboards.

#### Keyboard Shortcuts

```swift
.keyboardShortcut("n", modifiers: [.command])  // Cmd+N
.keyboardShortcut("s", modifiers: [.command])  // Cmd+S
.keyboardShortcut("w", modifiers: [.command, .shift])  // Cmd+Shift+W
```

**Standard Shortcuts:**
- Cmd+N: New item
- Cmd+S: Save
- Cmd+Z: Undo
- Cmd+Shift+Z: Redo
- Cmd+F: Find
- Cmd+W: Close window/tab
- Cmd+Q: Quit app

#### Discoverability

Show keyboard shortcuts when user holds Cmd key (system handles this for menu bar commands on Mac, but manually implement on iPad if needed).

### Popovers

Use popovers for contextual menus and secondary information:

```swift
.popover(isPresented: $showPopover) {
    SettingsView()
        .frame(width: 320, height: 400)
        .presentationCompactAdaptation(.popover)  // Stay as popover even in compact mode
}
```

### Drag and Drop

Support drag and drop between apps:

```swift
Text("Drag me")
    .draggable("Dragged text")

TextField("Drop here", text: $text)
    .dropDestination(for: String.self) { items, location in
        text = items.first ?? ""
        return true
    }
```

### Increased Content Density

iPad's larger screen allows for more content:

- Show additional columns in lists
- Display sidebars with navigation
- Reveal secondary information alongside primary content
- Use larger touch targets (still minimum 44x44pt) with more spacing

**Don't just make things bigger** - add more meaningful content and context.

---

## Game Design Guidelines

New in 2026, Apple provides specific guidance for designing game experiences on Apple platforms.

### Core Principles

When people play a game on an Apple device, they dive into the world you've designed while relying on the platform features they love.

### Quick Start Best Practices

#### Installation and Onboarding

**Download strategy:**
- Include maximum playable content in initial download
- **Keep download time to 30 minutes or less**
- Download additional content in the background during gameplay
- Let people play as soon as installation completes

**Default settings:**
- Choose best defaults based on device capabilities
  - Device resolution for optimal graphics
  - Automatic recognition of paired accessories and controllers
  - Player's accessibility settings
- Support platform's most common interaction methods by default

**Tutorial integration:**
- Integrate onboarding into playable tutorial
- Help people discover mechanics in game context
- Make written tutorials optional reference material, not prerequisites
- Engage players quickly and help them feel successful immediately

**Permission requests:**
- Don't bombard players with requests before gameplay starts
- Integrate requests into scenarios that require the data
  - Example: Request hand-tracking permission between cutscene and first hand-controlled action
- Defer rating/review requests until after quality time with game

### Text and UI Requirements

#### Text Legibility

**Contrast and size:**
- Ensure text contrasts well with background
- Use minimum recommended text size for each platform
- Support Dynamic Type for menus and dialogue
- Test readability on smallest supported screen size

#### Button Sizing (Platform-Specific)

| Platform | Minimum Size | Reason |
|----------|--------------|--------|
| iOS/iPadOS | 44x44pt | Touch interaction |
| macOS | 28x28pt | Mouse/trackpad precision |
| watchOS | 40x40pt | Small screen, touch |
| visionOS | 60pt diameter | Indirect gestures |

**Spacing:**
- Ensure buttons aren't too close together
- Prevent accidental taps/clicks
- Consider platform's typical input method

#### Resolution and Scaling

**Best practices:**
- Prefer resolution-independent textures and graphics (vector-based)
- Match game resolution to device resolution when necessary
- visionOS: Use vector art that scales dynamically based on viewing distance/angle

#### Layout Adaptation

**Device features:**
- Accommodate rounded corners
- Account for camera housing/notch
- Use platform-provided safe areas (see UIKit's `safeAreaInsets` or SwiftUI's `safeAreaInset`)

**Aspect ratio support:**
- Games must work at various aspect ratios: 16:10, 19.5:9, 4:3, etc.
- In-game menus must remain legible at all aspect ratios
- Support both orientations on iPhone and iPad
- Use dynamic layouts with relative constraints
- Avoid fixed layouts; create device-specific layouts only when necessary

#### Immersion vs Integration

Balance between immersive gameplay and platform integration:

**Immersive Experiences:**
- Full-screen gameplay with minimal UI
- Custom fonts and visual styles that match game aesthetic
- Hide system UI during active gameplay
- Custom audio and haptic feedback

**Platform Integration:**
- System features for non-gameplay UI (menus, settings, pause screens)
- Game Center for achievements and leaderboards
- Standard gestures and controls
- Accessibility features

### UI Patterns for Games

#### Main Menu

Use SwiftUI and HIG-compliant components for game menus:

```swift
struct GameMenuView: View {
    var body: some View {
        ZStack {
            // Custom game background
            Image("menu-background")
                .resizable()
                .ignoresSafeArea()
            
            VStack(spacing: 24) {
                // Game logo
                Image("game-logo")
                    .resizable()
                    .scaledToFit()
                    .frame(height: 120)
                
                // Menu buttons - use system styles for familiarity
                VStack(spacing: 16) {
                    Button("Play") { startGame() }
                        .buttonStyle(.borderedProminent)
                        .controlSize(.large)
                        .tint(.green)
                    
                    Button("Continue") { continueGame() }
                        .buttonStyle(.bordered)
                    
                    Button("Settings") { showSettings() }
                        .buttonStyle(.bordered)
                    
                    Button("Leaderboard") { showLeaderboard() }
                        .buttonStyle(.bordered)
                }
                .frame(maxWidth: 280)
            }
        }
    }
}
```

#### Pause Menu

Use sheets or popovers for pause screens:

```swift
.sheet(isPresented: $isPaused) {
    PauseMenuView()
        .presentationDetents([.medium])
        .presentationDragIndicator(.visible)
}
```

#### HUD (Heads-Up Display)

Keep in-game UI minimal and unobtrusive:

```swift
struct GameHUDView: View {
    let score: Int
    let health: Int
    
    var body: some View {
        VStack {
            HStack {
                // Score
                Label("\(score)", systemImage: "star.fill")
                    .font(.title3)
                    .foregroundStyle(.yellow)
                
                Spacer()
                
                // Health
                HStack(spacing: 4) {
                    ForEach(0..<health, id: \.self) { _ in
                        Image(systemName: "heart.fill")
                            .foregroundStyle(.red)
                    }
                }
            }
            .padding()
            .background(.ultraThinMaterial)
            
            Spacer()
        }
    }
}
```

### Controls and Input

#### Platform Default Interaction Methods

Each platform has expected default interaction methods:

| Platform | Primary Input | Secondary Inputs |
|----------|--------------|------------------|
| iOS | Touch | Game controller, keyboard (external) |
| iPadOS | Touch, Apple Pencil | Game controller, keyboard, trackpad |
| macOS | Keyboard + Mouse/Trackpad | Game controller |
| visionOS | Eyes + Hands (indirect/direct gestures) | Spatial game controller |
| watchOS | Touch, Digital Crown | - |

**Critical**: Support each platform's default method first, then add alternatives.

#### Touch Controls (iOS/iPadOS)

**Direct manipulation (preferred):**
- Touch directly on game elements when possible
- Avoid virtual joysticks if direct interaction works
- Use standard gestures: tap, swipe, pinch, rotate
- Provide immediate visual feedback

**Virtual controls:**
- Overlay virtual controls on game content when necessary
- Make controls semi-transparent to preserve game view
- Position controls for comfortable reach (bottom corners common)
- Allow control customization/repositioning when possible

**Touch-specific considerations:**
- Design for fat fingers (44x44pt minimum)
- Avoid critical controls near screen edges
- Test with actual hands, not mouse/trackpad

#### Game Controller Support

**Platform availability:**
- All platforms except watchOS support physical game controllers
- MFi (Made for iPhone) controllers recommended
- Support standard controller layouts

**Implementation:**
```swift
import GameController

// Detect connected controllers
NotificationCenter.default.addObserver(
    forName: .GCControllerDidConnect,
    object: nil,
    queue: .main
) { notification in
    guard let controller = notification.object as? GCController else { return }
    setupController(controller)
}

// Current controllers
let controllers = GCController.controllers()
```

**Best Practices:**
- Support both controller and alternative input seamlessly
- **Don't require controllers** - offer touch/keyboard alternatives
- Auto-detect and configure controllers
- Provide on-screen button hints that adapt to input method
- Support standard button mappings

**Core Haptics integration:**
```swift
// Play custom haptic patterns on supported controllers
controller.haptics?.createEngine(withLocality: .default)
```

#### Keyboard and Mouse (macOS/iPadOS)

**macOS expectations:**
- WASD or arrow keys for movement
- Mouse for camera control and aiming
- Spacebar for jump/action
- ESC for pause/menu
- Standard shortcuts (Cmd+Q to quit, etc.)

**iPadOS keyboard:**
- Support external keyboard shortcuts
- Provide keyboard shortcut overlay (hold Cmd key)
- Don't require keyboard - touch should always work

#### Apple Pencil (iPadOS)

For games requiring precision:
- Support Apple Pencil as drawing/pointing device
- Distinguish between Pencil and finger input when needed
- Support Pencil pressure and tilt for advanced interactions
- Consider double-tap gesture on Pencil (2nd gen)

#### Multi-Input Scenarios

**Combining input modes:**
- Allow simultaneous keyboard + mouse + game controller
- Example: Keyboard for movement, controller for combat, mouse for menu navigation
- Seamlessly switch between input methods during gameplay

### Platform Integration Features

#### Game Center

Game Center is Apple's social gaming network (available on all platforms).

**Features:**
- Progress tracking across devices
- Achievements and challenges
- Leaderboards (global, friends-only, time-based)
- Multiplayer matchmaking
- Turn-based gaming
- Friends list integration

**Integration:**
```swift
import GameKit

// Authenticate player
GKLocalPlayer.local.authenticateHandler = { viewController, error in
    if let vc = viewController {
        // Present sign-in UI
        present(vc, animated: true)
    } else if GKLocalPlayer.local.isAuthenticated {
        // Player signed in
        loadGameCenterData()
    }
}

// Report achievement
GKAchievement(identifier: "first_win").reportAchievements { error in
    // Handle result
}

// Submit score
GKScore(leaderboardIdentifier: "high_scores").report(score: 1000) { error in
    // Handle result
}
```

**Best practices:**
- Don't require Game Center - make it optional enhancement
- Integrate naturally into game flow
- Provide clear indication of Game Center status
- Respect player's privacy settings

#### iCloud Sync

Let players continue gameplay across devices.

**Implementation:**
```swift
// Enable iCloud in project capabilities
// Use NSUbiquitousKeyValueStore for simple data
NSUbiquitousKeyValueStore.default.set(gameProgress, forKey: "progress")

// Or use CloudKit for complex game state
let database = CKContainer.default().privateCloudDatabase
```

**What to sync:**
- Game progress/save state
- Player preferences and settings
- Unlocked content
- Achievements (if not using Game Center)

**Best practices:**
- Handle conflicts gracefully (prefer newer timestamp)
- Show sync status to player
- Allow offline play with sync when connection returns
- Don't sync constantly - batch updates

#### Haptics (Core Haptics)

Create custom tactile feedback for immersive experiences.

**Platform support:**
- iOS, iPadOS, tvOS (via game controller), visionOS
- Supported on many MFi game controllers

**Implementation:**
```swift
import CoreHaptics

// Create engine
let engine = try CHHapticEngine()
try engine.start()

// Define haptic pattern
let sharpness = CHHapticEventParameter(parameterID: .hapticSharpness, value: 1.0)
let intensity = CHHapticEventParameter(parameterID: .hapticIntensity, value: 1.0)
let event = CHHapticEvent(eventType: .hapticTransient, parameters: [sharpness, intensity], relativeTime: 0)

// Play pattern
let pattern = try CHHapticPattern(events: [event], parameters: [])
let player = try engine.makePlayer(with: pattern)
try player.start(atTime: 0)
```

**Use cases:**
- Weapon firing, impacts, collisions
- Ambient environmental effects
- UI feedback for menus and buttons
- Player damage or status changes

**Best practices:**
- Make haptics optional (accessibility setting)
- Don't overuse - reserve for significant events
- Combine with visual and audio feedback
- Test on actual devices, not simulator

#### Spatial Audio

Provide immersive, multichannel audio experiences.

**Benefits:**
- Automatically adapts to current device
- Immersive soundscape where supported
- Dynamic head tracking on AirPods
- Directionality in visionOS

**Implementation:**
```swift
import AVFoundation

// Use AVAudioEngine for 3D audio
let audioEngine = AVAudioEngine()
let environment = AVAudioEnvironmentNode()

audioEngine.attach(environment)
audioEngine.connect(playerNode, to: environment, format: audioFormat)

// Position audio source in 3D space
environment.listenerPosition = AVAudio3DPoint(x: 0, y: 0, z: 0)
playerNode.position = AVAudio3DPoint(x: 10, y: 0, z: -5)
```

**Best practices:**
- Provide spatial audio for environmental sounds
- Use directionality for enemy positions, objectives
- Combine with visual cues for accessibility
- Allow players to adjust audio balance

### Accessibility in Games

Even games must be accessible:

**Visual Accessibility:**
- Colorblind modes
- Adjustable text size (for menus and dialogue)
- High contrast modes
- Motion reduction options

**Audio Accessibility:**
- Subtitles for dialogue and important audio cues
- Visual indicators for audio events (enemies, alerts)
- Mono audio option

**Motor Accessibility:**
- Adjustable difficulty
- Customizable controls
- Auto-aim or aim assist options
- Configurable hold vs toggle for sustained actions

```swift
struct GameSettingsView: View {
    @AppStorage("colorblindMode") var colorblindMode = false
    @AppStorage("showSubtitles") var showSubtitles = true
    @AppStorage("aimAssist") var aimAssist = false
    
    var body: some View {
        Form {
            Section("Accessibility") {
                Toggle("Colorblind Mode", isOn: $colorblindMode)
                Toggle("Subtitles", isOn: $showSubtitles)
                Toggle("Aim Assist", isOn: $aimAssist)
            }
        }
    }
}
```

### Respect Platform Features

Even in full-screen games:

- **Don't disable Control Center** - Users need access to system controls
- **Support notifications** - Allow users to receive important alerts
- **Handle interruptions gracefully** - Pause when phone call comes in
- **Respect Do Not Disturb** - Don't play audio when device is silenced
- **Support Picture-in-Picture** - For video content in games

---

## Best Practices Summary (2026 Edition)

1. **Always use system fonts** - SF Pro Text/Display with Dynamic Type (mandatory)
2. **Always use semantic colors** - Ensure dark mode and increased contrast support
3. **Always use SF Symbols** - Consistent with system, automatic adaptations
4. **Always add accessibility** - Labels, hints, traits, Dynamic Type, high contrast
5. **Follow the four core principles** - Clarity, Deference, Depth, Consistency
6. **Embrace Liquid Glass** - Use materials, depth, and translucency appropriately
7. **Test on all platforms** - iOS, iPadOS, macOS differences
8. **Test Dynamic Type** - All accessibility sizes (AX1-AX5)
9. **Test dark mode** - Ensure readability in all appearance modes
10. **Follow spacing grid** - 8pt base unit for consistent rhythm
11. **Maintain touch targets** - 44x44pt minimum (iOS/iPadOS)
12. **Prioritize simplicity** - System conventions over custom designs
13. **Support multitasking** - iPad Split View and Slide Over
14. **Integrate platform features** - Game Center, keyboard shortcuts, Apple Pencil
15. **Never use same color for different meanings** - Color conveys specific intent

**Remember**: The goal is to create experiences that feel authentically Apple - familiar, intuitive, and delightful.

---

## Additional HIG Resources

For detailed guidance on specific patterns, components, and technologies, refer to the official Apple HIG pages below.

### Patterns

When implementing specific interaction patterns, consult these resources:

- [Charting Data](https://developer.apple.com/design/human-interface-guidelines/charting-data)
- [Drag and Drop](https://developer.apple.com/design/human-interface-guidelines/drag-and-drop)
- [Entering Data](https://developer.apple.com/design/human-interface-guidelines/entering-data)
- [Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)
- [File Management](https://developer.apple.com/design/human-interface-guidelines/file-management)
- [Going Full Screen](https://developer.apple.com/design/human-interface-guidelines/going-full-screen)
- [Loading](https://developer.apple.com/design/human-interface-guidelines/loading)
- [Modality](https://developer.apple.com/design/human-interface-guidelines/modality)
- [Multitasking](https://developer.apple.com/design/human-interface-guidelines/multitasking)
- [Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)
- [Searching](https://developer.apple.com/design/human-interface-guidelines/searching)
- [Settings](https://developer.apple.com/design/human-interface-guidelines/settings)

### Components

#### Content
- [Charts](https://developer.apple.com/design/human-interface-guidelines/charts)
- [Image Views](https://developer.apple.com/design/human-interface-guidelines/image-views)
- [Text Views](https://developer.apple.com/design/human-interface-guidelines/text-views)
- [Web Views](https://developer.apple.com/design/human-interface-guidelines/web-views)

#### Layout and Organization
- [Collections](https://developer.apple.com/design/human-interface-guidelines/collections)
- [Lists and Tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)
- [Split Views](https://developer.apple.com/design/human-interface-guidelines/split-views)
- [Tab Views](https://developer.apple.com/design/human-interface-guidelines/tab-views)

#### Menus and Actions
- [Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)
- [Context Menus](https://developer.apple.com/design/human-interface-guidelines/context-menus)
- [Menus](https://developer.apple.com/design/human-interface-guidelines/menus)
- [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)

#### Presentation
- [Action Sheets](https://developer.apple.com/design/human-interface-guidelines/action-sheets)
- [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)
- [Popovers](https://developer.apple.com/design/human-interface-guidelines/popovers)
- [Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)

#### Selection and Input
- [Pickers](https://developer.apple.com/design/human-interface-guidelines/pickers)
- [Segmented Controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)
- [Sliders](https://developer.apple.com/design/human-interface-guidelines/sliders)
- [Text Fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)
- [Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles)

#### Status
- [Progress Indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators)
- [Gauges](https://developer.apple.com/design/human-interface-guidelines/gauges)

### Inputs

- [Apple Pencil and Scribble](https://developer.apple.com/design/human-interface-guidelines/apple-pencil-and-scribble)
- [Game Controls](https://developer.apple.com/design/human-interface-guidelines/game-controls)
- [Gestures](https://developer.apple.com/design/human-interface-guidelines/gestures)
- [Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards)
- [Pointing Devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices)

### Technologies

- [Apple Pay](https://developer.apple.com/design/human-interface-guidelines/apple-pay)
- [Augmented Reality](https://developer.apple.com/design/human-interface-guidelines/augmented-reality)
- [Game Center](https://developer.apple.com/design/human-interface-guidelines/game-center)
- [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai)
- [iCloud](https://developer.apple.com/design/human-interface-guidelines/icloud)
- [In-App Purchase](https://developer.apple.com/design/human-interface-guidelines/in-app-purchase)
- [Sign in with Apple](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple)
- [Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets)

---

## Common Component Specifications

Quick reference for frequently used SwiftUI components.

### Buttons

**Styles:**
```swift
.buttonStyle(.automatic)           // Default (adapts to context)
.buttonStyle(.plain)               // No visual decoration
.buttonStyle(.bordered)            // Outlined border
.buttonStyle(.borderedProminent)   // Filled background (primary action)
.buttonStyle(.borderless)          // No border, minimal touch target
```

**Sizes:**
```swift
.controlSize(.mini)                // Smallest
.controlSize(.small)               // Small
.controlSize(.regular)             // Default
.controlSize(.large)               // Large (iOS)
```

**Roles:**
```swift
Button("Delete", role: .destructive) { }  // Red/destructive styling
Button("Cancel", role: .cancel) { }       // Cancel action
```

**Best Practices:**
- Use `.borderedProminent` for primary actions
- Use `.bordered` for secondary actions
- Ensure 44x44pt minimum touch target on iOS
- Always provide clear, action-oriented labels

### Text Fields

**Basic Usage:**
```swift
TextField("Placeholder", text: $text)
    .textFieldStyle(.roundedBorder)      // iOS default
    .textContentType(.emailAddress)      // Autofill hint
    .keyboardType(.emailAddress)         // Keyboard type
    .autocapitalization(.none)           // Capitalization
```

**Content Types:**
- `.emailAddress`, `.password`, `.username`
- `.name`, `.givenName`, `.familyName`
- `.telephoneNumber`, `.streetAddressLine1`
- `.creditCardNumber`, `.postalCode`

**Validation:**
```swift
TextField("Email", text: $email)
    .textInputAutocapitalization(.never)
    .keyboardType(.emailAddress)
    .submitLabel(.done)              // Return key label
    .onSubmit {
        // Validate and submit
    }
```

### Lists and Tables

**List Styles:**
```swift
.listStyle(.automatic)             // Platform default
.listStyle(.plain)                 // No background
.listStyle(.grouped)               // Grouped sections (iOS)
.listStyle(.insetGrouped)          // Inset grouped (iOS)
.listStyle(.sidebar)               // Sidebar style (macOS/iPadOS)
```

**Basic List:**
```swift
List {
    Section("Header") {
        ForEach(items) { item in
            Text(item.name)
        }
    } footer: {
        Text("Footer text")
    }
}
```

**Swipe Actions:**
```swift
List {
    ForEach(items) { item in
        Text(item.name)
            .swipeActions(edge: .trailing) {
                Button(role: .destructive) {
                    delete(item)
                } label: {
                    Label("Delete", systemImage: "trash")
                }
            }
    }
}
```

### Alerts

**Basic Alert:**
```swift
.alert("Title", isPresented: $showAlert) {
    Button("OK", role: .cancel) { }
    Button("Delete", role: .destructive) {
        // Destructive action
    }
} message: {
    Text("Message text")
}
```

**Text Input Alert:**
```swift
.alert("Enter Name", isPresented: $showAlert) {
    TextField("Name", text: $name)
    Button("OK") { }
    Button("Cancel", role: .cancel) { }
}
```

**Best Practices:**
- Keep titles short (2-3 words)
- Use sentence-case for titles
- Provide clear, action-oriented button labels
- Destructive buttons should use `.destructive` role
- Limit to 2-3 buttons maximum

### Sheets

**Presentation:**
```swift
.sheet(isPresented: $showSheet) {
    DetailView()
        .presentationDetents([.medium, .large])
        .presentationDragIndicator(.visible)
}
```

**Detents (iOS 16+):**
- `.medium` - Half screen
- `.large` - Full screen
- `.height(200)` - Custom height
- `.fraction(0.3)` - Fraction of screen

**Full Screen Cover:**
```swift
.fullScreenCover(isPresented: $showFullScreen) {
    FullScreenView()
}
```

### Pickers

**Menu Picker:**
```swift
Picker("Theme", selection: $theme) {
    Text("Light").tag(Theme.light)
    Text("Dark").tag(Theme.dark)
    Text("Auto").tag(Theme.auto)
}
.pickerStyle(.menu)
```

**Segmented Picker:**
```swift
Picker("View Mode", selection: $mode) {
    Label("Grid", systemImage: "square.grid.2x2").tag(Mode.grid)
    Label("List", systemImage: "list.bullet").tag(Mode.list)
}
.pickerStyle(.segmented)
```

**Wheel Picker:**
```swift
Picker("Hour", selection: $hour) {
    ForEach(0..<24) { hour in
        Text("\(hour)").tag(hour)
    }
}
.pickerStyle(.wheel)
```

### Toggles

**Basic Toggle:**
```swift
Toggle("Enable Feature", isOn: $isEnabled)
    .toggleStyle(.switch)           // iOS default
```

**Custom Toggle:**
```swift
Toggle(isOn: $isEnabled) {
    HStack {
        Image(systemName: "bell.fill")
        VStack(alignment: .leading) {
            Text("Notifications")
                .font(.headline)
            Text("Receive alerts and updates")
                .font(.caption)
                .foregroundStyle(.secondary)
        }
    }
}
```

**Button Toggle:**
```swift
Toggle("Bold", isOn: $isBold)
    .toggleStyle(.button)           // Button appearance
```

---

## Using These Resources

**When to consult official pages:**
1. Implementing a specific component for the first time
2. Need platform-specific guidance (iOS vs macOS vs iPadOS)
3. Advanced features or edge cases
4. Accessibility requirements for complex components
5. Integration with Apple technologies (Apple Pay, Game Center, etc.)

**Quick workflow:**
1. Use this document for basic component specs
2. Consult official HIG page for detailed guidance
3. Test implementation across platforms and accessibility settings
4. Verify compliance with all expectations

