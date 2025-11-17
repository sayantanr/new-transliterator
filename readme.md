# AI Transliterator App

A powerful React-based web application that transliterates text between 142+ writing scripts using AI technology. Support for text input, file uploads (TXT, ZIP), and OCR from images.

## Features

- 🌍 **142+ Scripts Support** - Convert between Latin, Devanagari, Arabic, Cyrillic, Chinese, Japanese, Korean, and 135+ more scripts
- 📝 **Multiple Input Methods**:
  - Direct text input
  - TXT file upload
  - ZIP file upload (extracts and processes text files)
  - Image upload with OCR capability
- 🤖 **AI-Powered** - Uses Claude Sonnet 4 for intelligent, context-aware transliteration
- 💾 **Download Results** - Save transliterated text as a file
- 🎨 **Modern UI** - Beautiful gradient design with responsive layout
- ⚡ **Fast Processing** - Real-time transliteration with loading indicators

## Supported Scripts

The app supports transliteration between 142+ scripts including:

**Modern Scripts:** Latin, Devanagari, Arabic, Cyrillic, Chinese, Japanese (Hiragana/Katakana), Korean (Hangul), Greek, Hebrew

**South Asian:** Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Oriya, Punjabi (Gurmukhi), Sinhala

**Southeast Asian:** Thai, Burmese, Khmer, Lao, Tibetan

**Middle Eastern:** Syriac, Thaana, Arabic variants

**African:** Tifinagh, N'Ko, Vai, Ethiopic, Adlam

**Historical/Ancient:** Phoenician, Cuneiform, Egyptian Hieroglyphs, Linear A/B, Old Persian, Runic, Gothic

...and many more!

## Installation

### Prerequisites

- Node.js 14+ and npm
- React 18+
- Anthropic API access (for AI functionality)

### Setup Steps

1. **Clone or create a new React app:**
```bash
npx create-react-app transliterator-app
cd transliterator-app
```

2. **Install dependencies:**
```bash
npm install lucide-react
npm install -D tailwindcss postcss autoprefixer
```

3. **Initialize Tailwind CSS:**
```bash
npx tailwindcss init -p
```

4. **Configure Tailwind** - Update `tailwind.config.js`:
```javascript
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

5. **Update `src/index.css`** - Add at the top:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

6. **Replace `src/App.js`** with the TransliteratorApp component code

7. **Run the application:**
```bash
npm start
```

The app will open at `http://localhost:3000`

## Usage

1. **Select Scripts:**
   - Choose your source script from the first dropdown
   - Choose your target script from the second dropdown

2. **Provide Input:**
   - **Option A:** Type or paste text directly into the text area
   - **Option B:** Upload a TXT file
   - **Option C:** Upload an image (JPG, PNG, etc.) - OCR will extract the text
   - **Option D:** Upload a ZIP file containing text files

3. **Transliterate:**
   - Click the "Transliterate" button
   - Wait for AI processing (usually takes a few seconds)

4. **Download:**
   - Review the transliterated output
   - Click "Download" to save as a text file

## API Configuration

**Note:** This app uses the Anthropic API for AI-powered transliteration and OCR.

- When running in Claude.ai artifacts, authentication is handled automatically
- For standalone deployment, you'll need to add API key handling:

```javascript
// Add to fetch headers:
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'your-api-key-here', // Add your API key
  'anthropic-version': '2023-06-01'
}
```

Get your API key from: https://console.anthropic.com/

## File Support

| File Type | Support | Description |
|-----------|---------|-------------|
| `.txt` | ✅ Full | Direct text extraction |
| `.zip` | ✅ Full | Extracts text files from archive |
| Images (`.jpg`, `.png`, `.jpeg`, `.webp`) | ✅ Full | OCR extraction with AI |
| `.pdf` | ⚠️ Planned | Coming soon |

## Technology Stack

- **React** - UI framework
- **Tailwind CSS** - Styling
- **Lucide React** - Icons
- **Claude Sonnet 4** - AI transliteration engine
- **Anthropic API** - OCR and text processing

## Project Structure

```
transliterator-app/
├── public/
├── src/
│   ├── App.js              # Main TransliteratorApp component
│   ├── index.js
│   ├── index.css
│   └── ...
├── package.json
├── tailwind.config.js
└── README.md
```

## Contributing

Contributions are welcome! Here are ways you can help:

- Add more scripts to the supported list
- Improve transliteration accuracy
- Add PDF support
- Enhance UI/UX
- Fix bugs and improve error handling
- Add unit tests

## Known Limitations

- ZIP file processing extracts text but may need additional handling for nested structures
- Maximum file size depends on API limits
- Some ancient/historical scripts may have limited support
- Requires internet connection for AI processing

## Troubleshooting

**Issue:** "Error during transliteration"
- Check your internet connection
- Verify API access (if running standalone)
- Ensure input text is not empty

**Issue:** OCR not working
- Verify image is clear and readable
- Supported formats: JPG, PNG, JPEG, WEBP
- Try preprocessing image for better contrast

**Issue:** Tailwind styles not applying
- Ensure `tailwind.config.js` content paths are correct
- Verify `@tailwind` directives are in `index.css`
- Restart development server

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Acknowledgments

- Built with Claude AI assistance
- Powered by Anthropic's Claude Sonnet 4
- Icons by Lucide React
- UI inspiration from modern web design trends

## Contact & Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check Anthropic documentation: https://docs.anthropic.com

---

Made with ❤️ using React and AI
