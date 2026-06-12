# 🎂 Birthday Surprise Website

A fun, interactive birthday letter website with a racing car theme!

## 🚀 Features

- 🔐 **Password Protected** - Unlock the surprise with a secret code
- 🏎️ **Interactive Car Animation** - Tap the racing car to reveal envelopes
- 📸 **Memory Gallery** - Upload photos and write memories
- 💌 **Birthday Letter** - Beautiful animated birthday message
- ✨ **Confetti Animation** - Celebrate with falling confetti
- 💾 **Local Storage** - Your photos and memories are saved in your browser

## 🔑 Password

Default password: `120606`

Change it in the `index.html` file in the `checkPassword()` function.

## 🎨 How to Use

1. **Enter Password** - Start by entering the secret code
2. **Tap the Car** - Click the racing car to trigger the surprise
3. **Choose an Envelope**:
   - 📸 **Our Memories** - Upload photos and write memories
   - 💌 **Special Letter** - Read the birthday letter
4. **Enjoy!** - The website saves your photos and memories

## ✏️ Customize Your Website

### Change the Birthday Message
Edit the letter content in `index.html` around line 400 (PAGE 4 section):
```html
<p class="handwriting text-lg text-gray-800...">Your custom message here!</p>
```

### Change the Password
Find the `checkPassword()` function and replace `'120606'` with your desired code:
```javascript
if (input.value === 'YOUR_PASSWORD_HERE') {
```

### Change Colors & Theme
Modify the Tailwind CSS classes in the HTML file to customize colors, fonts, and animations.

## 📱 Browser Compatibility

Works on all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## 🌐 Live Website

Your website is hosted at:
```
https://amiraheizyan-stack.github.io/birthday-letter/
```

## 💡 Tips

- Photos and memories are saved in your browser's localStorage
- Share the link and password with the birthday person
- Clear browser data to reset photos and memories
- Works on mobile devices too!

## 📝 License

Free to use and customize for your special occasions!

---

Made with ❤️ for special birthdays 🎉