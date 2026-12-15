# @buoy-gg/bottom-sheet

A React Native sheet that can also float as a window. You can set its header, footer and colors. Drag it to change its size.

## Features

- **Two modes.** Use it as a bottom sheet or a floating window.
- **Your look.** Set your own header, colors and styles.
- **Touch moves.** Drag to resize. Double-tap the header to switch modes. Triple-tap it to close.
- **Spring motion.** It moves with spring animations.
- **Stays on screen.** It keeps clear of safe areas and screen edges.
- **What it needs.** React, React Native and Buoy's shared UI package.
- **TypeScript.** It ships its own types.

## Installation

```bash
npm install @buoy-gg/bottom-sheet
# or
yarn add @buoy-gg/bottom-sheet
# or
pnpm add @buoy-gg/bottom-sheet
```

## Basic Usage

```tsx
import React, { useState } from 'react';
import { View, Text, Button } from 'react-native';
import { BottomSheet } from '@buoy-gg/bottom-sheet';

function MyComponent() {
  const [visible, setVisible] = useState(false);

  return (
    <View>
      <Button title="Open Bottom Sheet" onPress={() => setVisible(true)} />

      <BottomSheet
        visible={visible}
        onClose={() => setVisible(false)}
        header={{
          title: "My Bottom Sheet",
          subtitle: "Drag to resize"
        }}
      >
        <View style={{ padding: 20 }}>
          <Text>Your content here!</Text>
        </View>
      </BottomSheet>
    </View>
  );
}
```

To check it works, open the sheet and drag its header. Then switch modes and close it.

## Advanced Usage

These snippets use `visible` and `setVisible` from the code above. `YourContent` and `handleSave` stand for your own code.

### Custom Theme

```tsx
<BottomSheet
  visible={visible}
  onClose={() => setVisible(false)}
  theme={{
    primary: '#FF6B6B',
    secondary: '#4ECDC4',
    background: '#1A1A2E',
    panel: '#16213E',
    success: '#06FFA5',
  }}
>
  <YourContent />
</BottomSheet>
```

### With Footer

```tsx
<BottomSheet
  visible={visible}
  onClose={() => setVisible(false)}
  footer={
    <View style={{ padding: 16, borderTopWidth: 1, borderTopColor: '#ccc' }}>
      <Button title="Save" onPress={handleSave} />
    </View>
  }
  footerHeight={60}
>
  <YourContent />
</BottomSheet>
```

### Custom Header

```tsx
<BottomSheet
  visible={visible}
  onClose={() => setVisible(false)}
  header={{
    customContent: (
      <View style={{ padding: 16 }}>
        <Text style={{ fontSize: 18, fontWeight: 'bold' }}>
          Custom Header
        </Text>
      </View>
    )
  }}
>
  <YourContent />
</BottomSheet>
```

### Floating Window Mode

```tsx
<BottomSheet
  visible={visible}
  onClose={() => setVisible(false)}
  initialMode="floating"
  onModeChange={(mode) => console.log('Mode changed to:', mode)}
>
  <YourContent />
</BottomSheet>
```

### Height Control

```tsx
<BottomSheet
  visible={visible}
  onClose={() => setVisible(false)}
  initialHeight={500}
  minHeight={200}
  maxHeight={800}
>
  <YourContent />
</BottomSheet>
```

## Props

### BottomSheetProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `visible` | `boolean` | **required** | Controls visibility of the bottom sheet |
| `onClose` | `() => void` | **required** | Callback when sheet should close |
| `children` | `ReactNode` | **required** | Content to display in the sheet |
| `header` | `BottomSheetHeaderConfig` | `undefined` | Header configuration |
| `styles` | `CustomStyles` | `{}` | Custom styles for container and content |
| `minHeight` | `number` | `100` | Minimum height in bottom sheet mode |
| `maxHeight` | `number` | `screen height - safe area` | Maximum height in bottom sheet mode |
| `initialHeight` | `number` | `400` | Initial height in bottom sheet mode |
| `initialMode` | `'bottomSheet' \| 'floating'` | `'bottomSheet'` | Initial display mode |
| `onModeChange` | `(mode) => void` | `undefined` | Callback when mode changes |
| `footer` | `ReactNode` | `undefined` | Footer content (sticky at bottom) |
| `footerHeight` | `number` | `0` | Height of footer for content padding |
| `onBack` | `() => void` | `undefined` | Callback for back action (enables top-left corner tap) |
| `theme` | `Partial<Theme>` | `defaultTheme` | Custom color theme |
| `background` | `boolean` | `true` | Draws Buoy's tool background behind the body |

### BottomSheetHeaderConfig

| Prop | Type | Description |
|------|------|-------------|
| `title` | `string` | Header title text |
| `subtitle` | `string` | Header subtitle text |
| `customContent` | `ReactNode` | Custom header content (replaces title/subtitle) |
| `hideCloseButton` | `boolean` | Does nothing for now. The header has no close button. |

## Gestures

- **Drag Header** - Resize bottom sheet or move floating window
- **Double Tap Header** - Toggle between bottom sheet and floating modes
- **Triple Tap Header** - Close the sheet
- **Drag Corner (Floating)** - Resize floating window
- **Tap Top-Right Corner (Floating)** - Close the sheet
- **Tap Top-Left Corner (Floating)** - Trigger back action (if `onBack` is provided)
- **Fast Swipe Down** - Close bottom sheet

## Performance

The sheet uses React Native's own animations and gestures. How smooth it runs depends on the phone, what is in the sheet and your app. Test drag and resize with real content.

## TypeScript

These types are exported:

```tsx
import {
  BottomSheet,
  BottomSheetProps,
  BottomSheetMode,
  BottomSheetHeaderConfig
} from '@buoy-gg/bottom-sheet';
```

## License

Proprietary software. See the [Buoy terms](https://buoy.gg/terms).

## Credits

Based on the JsModal component from the React Native Buoy toolkit.
