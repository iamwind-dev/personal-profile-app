# Personal Profile App 🚀

A beautiful, responsive Flutter application showcasing a developer's personal information with dark mode support and smooth animations.

## ✨ Features

- **Clean Modern UI**: Minimalist design with consistent spacing and rounded corners
- **Dark Mode Toggle**: Switch between light and dark themes seamlessly
- **Responsive Layout**: Adapts to mobile, tablet, and web screens
- **Reusable Widgets**: Custom `InfoTile` and `SkillChip` widgets following DRY principles
- **Smooth Animations**: Fade-in animation on profile section load
- **URL Launching**: Opens email, phone, GitHub, and LinkedIn links
- **Hot Reload Support**: Instant UI testing during development

## 📱 Screens

### Profile Header
- CircleAvatar with profile image
- Name and role display
- Short bio section

### Contact Information
- Email with `mailto:` link
- Phone with `tel:` link
- GitHub profile link
- LinkedIn profile link

### Skills Section
- Display skills using chips
- Icons for each technology
- Wrapped layout for responsive display

### Social Links
- Quick access to social media profiles
- Icon buttons with labels
- External URL launching

## 🛠️ Technologies Used

- **Flutter SDK**: 3.9.2+
- **Dart**: 3.9.2+
- **Packages**:
  - `url_launcher`: ^6.3.1 - For opening URLs
  - `google_fonts`: ^6.2.1 - For beautiful Poppins font
  - `cupertino_icons`: ^1.0.8 - For iOS-style icons

## 📂 Project Structure

```
lib/
├── main.dart                    # App entry point with theme management
├── screens/
│   └── profile_screen.dart     # Main profile screen with all sections
├── widgets/
│   ├── info_tile.dart          # Reusable contact info tile widget
│   └── skill_chip.dart         # Reusable skill chip widget
└── theme/
    └── app_theme.dart          # Centralized theme configuration

assets/
└── images/
    └── profile.jpg             # Profile image (add your own)
```

## 🚀 Getting Started

### Prerequisites
- Flutter SDK installed (3.0.0 or higher)
- An IDE (VS Code, Android Studio, or IntelliJ IDEA)
- An emulator or physical device

### Installation

1. **Clone or download the project**

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Add your profile image (optional)**
   - Add your profile image to `assets/images/profile.jpg`
   - Uncomment the `backgroundImage` line in `profile_screen.dart`:
     ```dart
     CircleAvatar(
       radius: avatarRadius,
       backgroundImage: AssetImage('assets/images/profile.jpg'),
     )
     ```

4. **Customize your information**
   - Open `lib/screens/profile_screen.dart`
   - Update the following:
     - Name (line ~80)
     - Role (line ~90)
     - Bio (line ~110)
     - Email (line ~140)
     - Phone (line ~146)
     - GitHub URL (line ~152)
     - LinkedIn URL (line ~159)
     - Skills list (line ~172)
     - Social links (line ~240)

5. **Run the app**
   ```bash
   flutter run
   ```

## 🎨 Customization

### Changing Colors
Edit `lib/theme/app_theme.dart` to customize the color scheme:
```dart
static const Color _lightPrimaryColor = Color(0xFF6366F1); // Change this
static const Color _lightSecondaryColor = Color(0xFF8B5CF6); // And this
```

### Adding More Skills
Edit the skills list in `lib/screens/profile_screen.dart`:
```dart
final skills = [
  {'name': 'Your Skill', 'icon': Icons.your_icon},
  // Add more skills here
];
```

### Changing Font
The app uses Google Fonts (Poppins). To change it:
1. Open `lib/theme/app_theme.dart`
2. Replace `GoogleFonts.poppins` with your preferred font

## 📱 Responsive Design

The app uses two layout strategies:

1. **Mobile Layout** (width < 800px): Single-column vertical scrolling
2. **Wide Screen Layout** (width ≥ 800px): Two-column layout with constrained max width

This is achieved using `LayoutBuilder` which rebuilds the UI based on available space.

## 🔥 Hot Reload

This app is designed to work seamlessly with Flutter's hot reload feature:
1. Make changes to the code
2. Save the file or press `r` in the terminal
3. See changes instantly without losing app state

## 🌐 Web Support

To run on web:
```bash
flutter run -d chrome
```

## 📦 Building for Release

### Android
```bash
flutter build apk --release
```

### iOS
```bash
flutter build ios --release
```

### Web
```bash
flutter build web --release
```

## 📝 Code Structure Highlights

### Reusable Widgets
- **InfoTile**: Displays contact information with icon, title, subtitle, and URL
- **SkillChip**: Shows individual skills as chips
- **SkillsSection**: Wraps multiple skill chips with a title

### Theme Management
- Centralized theme in `app_theme.dart`
- Support for both light and dark modes
- Consistent styling across all widgets

### Animation
- Fade-in animation using `AnimationController`
- Smooth transition when profile loads

### URL Launching
- Opens external links using `url_launcher` package
- Supports email, phone, and web URLs

## 🎓 Learning Concepts

This project demonstrates:
- ✅ StatefulWidget and state management
- ✅ Column, Row, and Stack layouts
- ✅ Card, ListTile, CircleAvatar, and Divider widgets
- ✅ Responsive design with LayoutBuilder and MediaQuery
- ✅ Theme management (light/dark mode)
- ✅ Custom reusable widgets
- ✅ Animation basics
- ✅ Package integration
- ✅ Asset management

## 🐛 Troubleshooting

### Images not showing
- Ensure `assets/images/` is listed in `pubspec.yaml`
- Run `flutter pub get` after adding assets
- Check image file path and name

### URL launcher not working
- On iOS: Add URL schemes to `Info.plist`
- On Android: Queries declaration may be needed in `AndroidManifest.xml`

### Dark mode not working
- Ensure device/emulator supports theme switching
- Check that `themeMode` is set correctly in MaterialApp

## 📄 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 👨‍💻 Author

Created as a demonstration of Flutter layout, styling, and theming concepts.

---

**Happy Coding! 🎉**

If you have any questions or suggestions, feel free to reach out or create an issue.
