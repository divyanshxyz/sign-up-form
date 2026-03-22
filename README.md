# Aura Creative Community - Sign Up Form

A modern, responsive sign-up form for the Aura Creative Community platform. This project features a visually appealing design with a botanical-themed background and a clean form layout.

![Screenshot of page](./images/image.png)

## Overview

This is a registration page that allows new users to join Aura, a global community of over 50,000 creators. The form collects essential user information and implements validation to ensure data quality.

## Features

- **Split Layout**: Left side displays a botanical background image with the Aura logo, right side contains the sign-up form
- **Form Validation**:
  - Password validation: Must be at least 8 characters with uppercase, lowercase, number, and special character
  - Email field with email format validation
  - Password confirmation matching
- **Responsive Design**: Uses flexbox and CSS Grid for flexible layout
- **Custom Typography**: Includes custom Norse font for the logo text
- **Modern Styling**:
  - Smooth focus states on input fields
  - Shadow effects for depth
  - Semi-transparent logo overlay on background image
  - Color-coded validation states

## Project Structure

```
sign-up-form/
├── index.html          # Main HTML structure
├── style.css           # Styling and layout
├── fonts/              # Custom fonts (Norse)
│   ├── norse-webfont.woff2
│   ├── norse-webfont.woff
│   ├── norse-bold-webfont.woff2
│   └── norse-bold-webfont.woff
├── images/             # Background and logo images
│   ├── halie-west-25xggax4bSA-unsplash.jpg
│   └── odin-lined.png
└── README.md           # This file
```

## Form Fields

1. **First Name** - Text input (e.g., Jane)
2. **Last Name** - Text input (e.g., Doe)
3. **Email Address** - Email input with format validation
4. **Phone Number** - Telephone input (e.g., +91 91234 56789)
5. **Password** - Password input with strength requirements
   - Minimum 8 characters
   - At least one uppercase letter
   - At least one lowercase letter
   - At least one number
   - At least one special character
6. **Confirm Password** - Password input for verification

## Design Details

### Layout
- **Left Section**: Takes up 50% of the viewport with a full-height background image
- **Right Section**: Takes up 50% of the viewport with the form
- Both sections have a minimum height of 100vh

### Color Scheme
- **Primary Green**: `#596D48` (buttons and accents)
- **Light Background**: `#f3f5f1` (form container background)
- **Text Color**: `#4b5563` (labels)
- **Overlay**: `rgba(0, 0, 0, 0.5)` (logo background)

### Typography
- **Main Font**: System UI stack (Segoe UI, Roboto, etc.)
- **Logo Font**: Custom Norse Bold
- **Form Labels**: 12px, uppercase, bold

## Usage

1. Open `index.html` in a web browser
2. Fill in all required fields
3. Password must meet the specified requirements (shown in the input title)
4. Click "Create Account" to submit the form

**Note**: The form submission currently doesn't process data. Backend integration would be needed for actual account creation.

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Requires modern CSS features (Flexbox, Grid, CSS Custom Properties)

## Customization

### Changing Colors
Modify the hex values in `style.css`:
- Button color: Change `#596D48`
- Background color: Change `#f3f5f1`

### Custom Fonts
Font files are referenced in `style.css` using `@font-face`. Replace the font file paths if using different custom fonts.

### Images
Replace the background image and logo in the `images/` folder:
- Background: `halie-west-25xggax4bSA-unsplash.jpg`
- Logo: `odin-lined.png`

## Validation Rules

- All fields are required
- Email must be in valid email format
- Password must match the specified pattern
- Confirm Password must match Password field

## Future Enhancements

- [ ] Add form submission to backend API
- [ ] Implement password strength indicator
- [ ] Add terms and conditions checkbox
- [ ] Implement two-factor authentication option
- [ ] Add social login options
- [ ] Responsive mobile design improvements
- [ ] Password visibility toggle

## Credits

- Background photo by Halie West on [Unsplash](https://unsplash.com/)
- Font: Norse Bold

## License

This project is created as part of The Odin Project curriculum.
