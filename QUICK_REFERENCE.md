# 🚀 Quick Reference Card - Personal Profile App

## 📋 File Overview

| File | Purpose | Key Content |
|------|---------|-------------|
| `main.dart` | App entry point | Theme toggle, MaterialApp setup |
| `profile_screen.dart` | Main screen | Profile, contacts, skills, social |
| `app_theme.dart` | Theming | Light/dark colors, fonts, styles |
| `info_tile.dart` | Contact widget | Reusable contact display |
| `skill_chip.dart` | Skill widget | Reusable skill tags |

---

## 🎯 Common Tasks

### Run the App
```bash
flutter pub get        # Install dependencies
flutter run           # Run on device/emulator
flutter run -d chrome # Run on web
```

### Customize Your Info
**File:** `lib/screens/profile_screen.dart`

```dart
// Line 80 - Change name
Text('John Developer')  →  Text('Your Name')

// Line 90 - Change role
Text('🚀 Flutter Developer')  →  Text('Your Role')

// Line 110 - Change bio
Text('Your bio here...')

// Line 140-159 - Change contact info
InfoTile(
  subtitle: 'your.email@example.com',
  url: 'mailto:your.email@example.com',
)
```

### Add Profile Image
1. Add image: `assets/images/profile.jpg`
2. Update code in `profile_screen.dart` (~line 75):
```dart
CircleAvatar(
  radius: avatarRadius,
  backgroundImage: AssetImage('assets/images/profile.jpg'),
  // Remove: child: Icon(...)
)
```

### Change Colors
**File:** `lib/theme/app_theme.dart`

```dart
// Line 13-14 - Light mode
static const Color _lightPrimaryColor = Color(0xFF6366F1);
static const Color _lightSecondaryColor = Color(0xFF8B5CF6);

// Line 19-20 - Dark mode
static const Color _darkPrimaryColor = Color(0xFF818CF8);
static const Color _darkSecondaryColor = Color(0xFFA78BFA);
```

### Add Skills
**File:** `lib/screens/profile_screen.dart` (line ~172)

```dart
final skills = [
  {'name': 'Flutter', 'icon': Icons.flutter_dash},
  {'name': 'Your Skill', 'icon': Icons.code},  // Add here
];
```

---

## 🎨 Widget Cheat Sheet

### Layout Widgets
```dart
Column(children: [...])          // Vertical stack
Row(children: [...])             // Horizontal stack
Wrap(children: [...])            // Wrapping layout
Stack(children: [...])           // Overlapping layers
Container(child: ...)            // Box with styling
Card(child: ...)                 // Elevated card
Padding(padding: ..., child: ..) // Add padding
```

### Common Properties
```dart
padding: EdgeInsets.all(16)           // All sides
margin: EdgeInsets.symmetric(         // Symmetrical
  horizontal: 16, 
  vertical: 8
)
decoration: BoxDecoration(            // Styling
  color: Colors.blue,
  borderRadius: BorderRadius.circular(16),
)
```

### Spacing
```dart
SizedBox(height: 16)            // Vertical space
SizedBox(width: 16)             // Horizontal space
Divider()                       // Horizontal line
VerticalDivider()              // Vertical line
```

---

## 💾 Important Code Patterns

### State Management
```dart
class MyWidget extends StatefulWidget {
  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  bool _value = false;
  
  void _updateValue() {
    setState(() {
      _value = !_value;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Switch(
      value: _value,
      onChanged: (newValue) => _updateValue(),
    );
  }
}
```

### Responsive Layout
```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth > 800) {
      return WideLayout();
    } else {
      return MobileLayout();
    }
  },
)
```

### Theme Access
```dart
final theme = Theme.of(context);
theme.colorScheme.primary        // Primary color
theme.textTheme.bodyLarge       // Text style
theme.iconTheme.color           // Icon color
```

### URL Launching
```dart
Future<void> _launchUrl(String url) async {
  final Uri uri = Uri.parse(url);
  if (await canLaunchUrl(uri)) {
    await launchUrl(uri, mode: LaunchMode.externalApplication);
  }
}

// Usage:
onTap: () => _launchUrl('https://example.com')
onTap: () => _launchUrl('mailto:email@example.com')
onTap: () => _launchUrl('tel:+1234567890')
```

---

## 🔧 pubspec.yaml Quick Edit

### Add Dependencies
```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  url_launcher: ^6.3.1
  google_fonts: ^6.2.1
  your_new_package: ^version    # Add here
```

### Add Assets
```yaml
flutter:
  assets:
    - assets/images/
    - assets/icons/             # Add more
```

After editing: `flutter pub get`

---

## 📱 Testing Checklist

- [ ] Light mode works
- [ ] Dark mode works
- [ ] Theme toggle works
- [ ] All links open correctly
- [ ] Email opens mail app
- [ ] Phone opens dialer
- [ ] Social links open browser
- [ ] Responsive on mobile
- [ ] Responsive on tablet
- [ ] Responsive on web
- [ ] Portrait orientation
- [ ] Landscape orientation
- [ ] Animation plays on load
- [ ] Hot reload works

---

## 🎨 Color Picker

Popular color schemes:
```dart
// Blue theme
Color(0xFF2196F3)  // Blue
Color(0xFF1976D2)  // Dark Blue

// Purple theme
Color(0xFF9C27B0)  // Purple
Color(0xFF7B1FA2)  // Dark Purple

// Green theme
Color(0xFF4CAF50)  // Green
Color(0xFF388E3C)  // Dark Green

// Orange theme
Color(0xFFFF9800)  // Orange
Color(0xFFF57C00)  // Dark Orange

// Indigo (current)
Color(0xFF6366F1)  // Indigo
Color(0xFF4F46E5)  // Dark Indigo
```

Find more colors: [materialui.co/colors](https://materialui.co/colors)

---

## 🔥 Hot Reload Commands

| Action | Command |
|--------|---------|
| Hot Reload | `r` in terminal or Save file |
| Hot Restart | `R` in terminal |
| Quit | `q` in terminal |
| Help | `h` in terminal |

---

## 📊 Project Stats

- **Total Files**: 5 main Dart files
- **Lines of Code**: ~800 lines (well-commented)
- **Dependencies**: 3 (url_launcher, google_fonts, cupertino_icons)
- **Widgets**: 10+ custom and reusable
- **Screens**: 1 (responsive for all sizes)
- **Themes**: 2 (light and dark)

---

## 🐛 Quick Fixes

### Problem: "Packages not found"
```bash
flutter pub get
flutter clean
flutter pub get
```

### Problem: "Assets not loading"
Check `pubspec.yaml`:
```yaml
flutter:
  assets:
    - assets/images/  # ✅ Correct indentation
```

### Problem: "Hot reload not working"
```bash
# In terminal, press:
R  # Hot restart (capital R)
```

### Problem: "Theme not updating"
```dart
// Make sure you have:
MaterialApp(
  theme: AppTheme.lightTheme(),
  darkTheme: AppTheme.darkTheme(),
  themeMode: _isDarkMode ? ThemeMode.dark : ThemeMode.light, // ✅
)
```

---

## 📚 Learning Path

1. ✅ **You are here!** - Built a complete app
2. **Next:** Add navigation (multiple screens)
3. **Then:** Connect to Firebase
4. **Advanced:** State management (Provider/Riverpod)
5. **Pro:** Publish to App Store/Play Store

---

## 🎯 Customization Priority

**Must Change (5 mins):**
- [ ] Name
- [ ] Role
- [ ] Bio
- [ ] Email
- [ ] Phone

**Should Change (10 mins):**
- [ ] Skills list
- [ ] Social media links
- [ ] Colors (optional)

**Nice to Have (20 mins):**
- [ ] Profile image
- [ ] Additional sections
- [ ] Custom animations

---

## 💡 Pro Tips

1. **Use `const`** - Makes app faster
   ```dart
   const Text('Hello')  // ✅ Better
   Text('Hello')        // ⚠️ Slower
   ```

2. **Extract Widgets** - Keep code clean
   ```dart
   // Instead of nested widgets, create separate widgets
   Widget _buildHeader() { ... }
   ```

3. **Hot Reload** - Use it constantly!
   - Change code → Save → See instantly

4. **Comments** - Help future you
   ```dart
   // This opens the email app
   _launchUrl('mailto:...');
   ```

5. **Format Code** - Right-click → Format Document

---

## 🌐 Useful Links

- **Flutter Docs**: [flutter.dev](https://flutter.dev)
- **Packages**: [pub.dev](https://pub.dev)
- **Icons**: [fonts.google.com/icons](https://fonts.google.com/icons)
- **Colors**: [materialui.co/colors](https://materialui.co/colors)
- **Fonts**: [fonts.google.com](https://fonts.google.com)

---

## 📞 Need Help?

1. Check error message carefully
2. Google: "flutter [your error]"
3. Check official docs
4. Ask in Flutter community

**Common search patterns:**
- "flutter how to [task]"
- "flutter [widget name] example"
- "flutter [error message]"

---

## ✨ What You've Learned

✅ Flutter project structure  
✅ StatefulWidget vs StatelessWidget  
✅ Theme management (light/dark)  
✅ Responsive layouts  
✅ Reusable widgets  
✅ Animations basics  
✅ Package integration  
✅ URL launching  
✅ Material Design  
✅ Hot reload workflow  

**You're now a Flutter developer! 🎉**

---

**Keep this card handy while customizing your app!**

_Last updated: 2025_
