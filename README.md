# Figma to Code Converter

A powerful web application that transforms Figma designs into clean, responsive code. Convert your design files into HTML, CSS, and JavaScript with support for multiple frameworks and styling approaches.

## ✨ Features

- **Direct Figma Integration**: Connect directly to Figma using API tokens
- **Multiple Framework Support**: Generate code for HTML/CSS, React, Vue.js, and Angular
- **CSS Framework Options**: Support for Vanilla CSS, Tailwind CSS, Bootstrap, and Styled Components
- **Live Preview**: See your converted design in real-time
- **Code Export**: Copy generated code with syntax highlighting
- **Responsive Design**: Automatically generated responsive styles
- **Interactive Elements**: Smart detection of buttons and interactive components

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Figma account and API token

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd figma-to-code-converter
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

### Alternative: Static File Server

If you prefer to run without the Node.js server:

```bash
npm run serve
```

This will serve the static files on `http://localhost:3000`

## 🔧 Setup

### Getting Your Figma API Token

1. Go to [Figma Account Settings](https://www.figma.com/settings)
2. Scroll down to "Personal Access Tokens"
3. Click "Create new token"
4. Give it a name and copy the generated token
5. **Keep this token secure!**

### Figma File URL Format

Your Figma URL should look like:
```
https://www.figma.com/file/[FILE_ID]/[FILE_NAME]
```

## 🎯 Usage

### Basic Workflow

1. **Enter Figma Details**
   - Paste your Figma file URL
   - Enter your API token

2. **Choose Your Stack**
   - Select target framework (HTML/CSS, React, Vue, Angular)
   - Pick CSS framework (Vanilla, Tailwind, Bootstrap, Styled Components)

3. **Convert**
   - Click "Convert Design to Code"
   - Wait for the magic to happen ✨

4. **Review & Export**
   - Preview your converted design
   - Switch between HTML, CSS, and JavaScript tabs
   - Copy code snippets as needed

### Supported Design Elements

- **Layout Components**: Frames, groups, sections
- **Text Elements**: Headings, paragraphs, labels
- **Interactive Elements**: Buttons, links, forms
- **Visual Elements**: Images, icons, shapes
- **Styling**: Colors, typography, spacing, borders

## 📁 Project Structure

```
figma-to-code-converter/
├── public/
│   ├── index.html          # Main HTML file
│   ├── styles.css          # Application styling
│   └── script.js           # Client-side JavaScript
├── src/
│   └── server.js           # Node.js server (optional)
├── assets/                 # Static assets
├── package.json            # Dependencies and scripts
└── README.md              # This file
```

## 🛠️ Development

### Available Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with auto-reload
- `npm run build` - Build for production (if using webpack)
- `npm run serve` - Serve static files

### Adding New Framework Support

1. Update the framework dropdown in `public/index.html`
2. Add framework-specific generation logic in `generateCodeFromDesign()`
3. Create templates for the new framework in the appropriate functions

### Extending CSS Framework Support

1. Add new option to CSS framework dropdown
2. Implement framework-specific styling in `generateCSS()` function
3. Add any required CDN links or build processes

## 🔌 API Endpoints

When using the Node.js server:

- `GET /` - Serve main application
- `POST /api/figma/file/:fileId` - Proxy Figma API calls
- `POST /api/figma/file/:fileId/nodes` - Get specific nodes
- `POST /api/generate-code` - Advanced code generation

## ⚡ Performance Tips

- Use specific node IDs when possible to reduce API calls
- Cache Figma responses for repeated conversions
- Optimize generated CSS by removing duplicate rules
- Use the server-side endpoints for better CORS handling

## 🔒 Security Notes

- Never expose your Figma API token in client-side code
- Use environment variables for sensitive configuration
- Implement rate limiting for API endpoints
- Validate all user inputs

## 📝 Limitations

- Complex animations are not supported
- Some advanced Figma features may not convert perfectly
- Generated code may need manual refinement
- Large files may take longer to process

## 🎨 Customization

### Styling the Interface

Edit `public/styles.css` to customize the application appearance:

- Change color scheme
- Modify layout and spacing
- Add new UI components
- Implement dark mode

### Code Generation Logic

Modify the generation functions in `public/script.js`:

- `generateCodeFromDesign()` - Main conversion logic
- `processFrame()` - Frame/component processing
- `processNode()` - Individual element processing

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Troubleshooting

### Common Issues

**"Invalid Figma URL" Error**
- Ensure your URL includes the file ID
- Check that the file is publicly accessible or you have permission

**"Failed to fetch Figma design" Error**
- Verify your API token is correct and active
- Check if the file exists and is accessible
- Ensure your token has appropriate permissions

**Empty or Incorrect Code Generation**
- Check if your design has frames or components
- Verify the design structure is supported
- Try with a simpler design first

**CORS Issues**
- Use the Node.js server instead of static file serving
- Ensure proxy endpoints are working correctly

### Getting Help

- Check the browser console for detailed error messages
- Review the network tab for failed API calls
- Open an issue on GitHub with reproduction steps

## 🔮 Future Enhancements

- [ ] Advanced animation support
- [ ] Component library generation
- [ ] Design system integration
- [ ] Batch processing of multiple files
- [ ] Plugin marketplace for custom generators
- [ ] Real-time collaboration features
- [ ] Advanced responsive breakpoints
- [ ] Accessibility improvements
- [ ] Performance optimizations

---

**Made with ❤️ for designers and developers**
