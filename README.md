# Certificate Generator - Offline Bulk Certificate Creator

A fully offline, serverless web application for generating hundreds of certificates in seconds. Perfect for organizations, educational institutions, and event organizers who need to create professional certificates quickly without relying on backend servers.

## 🚀 Features

### Core Functionality
- **📊 Data Upload**: Support for CSV and Excel files with drag-and-drop interface
- **🎨 Template Designer**: Built-in drag-and-drop editor using Fabric.js
- **🔗 Field Mapping**: Intelligent mapping between participant data and certificate placeholders
- **⚡ Bulk Generation**: Generate 50+ certificates in under 10 seconds
- **💾 Export Options**: Download as PDF/PNG, single files or ZIP archives
- **🌐 Offline Support**: Full PWA functionality with Service Worker caching
- **💾 Local Storage**: Auto-save progress using IndexedDB

### Technical Highlights
- **Progressive Web App**: Installable on desktop and mobile devices
- **Service Worker**: Caches all resources for offline operation
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Modern UI**: Clean, intuitive interface built with Tailwind CSS
- **Performance Optimized**: Efficient rendering and memory management

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **UI Framework**: Tailwind CSS
- **Libraries**:
  - PapaParse - CSV parsing
  - SheetJS - Excel file handling
  - Fabric.js - Canvas manipulation and template editing
  - jsPDF - PDF generation
  - html2canvas - Image export
  - JSZip - ZIP file creation
- **PWA**: Service Worker, Web App Manifest
- **Storage**: IndexedDB, LocalStorage

## 📦 Installation & Setup

### Local Development
1. Clone or download the project files
2. Serve the project using a local web server (required for Service Worker):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```
3. Open `http://localhost:8000` in your browser

### Production Deployment
1. Upload all files to your web server
2. Ensure HTTPS is enabled (required for PWA features)
3. The application will automatically register the Service Worker

## 🎯 Quick Start Guide

### Step 1: Upload Participant Data
- Prepare your data in CSV or Excel format
- Required columns: Name, Email, Event, Date (customizable)
- Use the sample CSV as a template
- Drag and drop or click to upload

### Step 2: Design Certificate Template
- Upload a background image (PNG/JPG) or use blank canvas
- Add text fields using placeholder format: `{{FieldName}}`
- Customize fonts, colors, and positioning
- Save your template design

### Step 3: Map Fields
- Automatically maps fields with matching names
- Manually adjust mappings as needed
- Preview how data will appear on certificates

### Step 4: Generate & Export
- Choose export format (PDF or PNG)
- Select export mode (single files or ZIP archive)
- Click generate and watch real-time progress
- Download your certificates

## 📋 Sample Data Format

```csv
Name,Email,Event,Date
John Doe,john@example.com,Web Development Workshop,2024-01-15
Jane Smith,jane@example.com,React Summit,2024-01-20
Bob Johnson,bob@example.com,JavaScript Conference,2024-01-25
```

## 🌐 Offline Usage

The application works completely offline once loaded:

1. **Initial Load**: Connect to internet and visit the app
2. **Caching**: Service Worker automatically caches all resources
3. **Offline Mode**: Disconnect from internet and continue using
4. **Data Persistence**: All work is saved locally

## 🔧 Configuration

### Customization Options
- **Certificate Dimensions**: Modify canvas size in `app.js`
- **Font Options**: Add more fonts to the font selector
- **Export Settings**: Adjust PDF quality and image resolution
- **UI Themes**: Customize colors via Tailwind CSS classes

### Performance Tuning
- **Batch Processing**: Adjust certificate batch size for optimal performance
- **Memory Management**: Clear canvas objects between generations
- **Caching Strategy**: Configure Service Worker cache policies

## 📱 PWA Features

### Installation
- **Desktop**: Click install icon in browser address bar
- **Mobile**: Use "Add to Home Screen" option
- **Offline**: Full functionality without internet connection

### Storage
- **Progress Auto-save**: Work is saved automatically every 30 seconds
- **Template Storage**: Save and reuse certificate templates
- **Data Caching**: Participant data stored locally

## 🎨 Template Design Tips

### Best Practices
- **High Resolution**: Use high-quality background images (300 DPI)
- **Contrast**: Ensure text is readable against background
- **Font Selection**: Use professional, readable fonts
- **Layout**: Leave adequate margins for printing

### Placeholder Fields
Use double curly braces for dynamic content:
- `{{Name}}` - Participant name
- `{{Event}}` - Event title
- `{{Date}}` - Certificate date
- `{{Email}}` - Participant email

## 🚀 Performance Benchmarks

- **Generation Speed**: 50 certificates in ~8 seconds
- **Memory Usage**: <100MB for 100 certificates
- **Offline Support**: 100% functionality
- **Mobile Performance**: Smooth on devices with 2GB+ RAM

## 🔒 Security & Privacy

- **Local Processing**: All data processed locally, never sent to servers
- **No Tracking**: No analytics or tracking scripts
- **Data Privacy**: Participant data never leaves the browser
- **Secure Storage**: Encrypted local storage options available

## 🐛 Troubleshooting

### Common Issues
- **Service Worker Not Registering**: Ensure HTTPS in production
- **Canvas Not Loading**: Check browser compatibility
- **File Upload Failing**: Verify file format and size limits
- **Export Not Working**: Clear browser cache and retry

### Browser Compatibility
- **Chrome**: Full support (recommended)
- **Firefox**: Full support
- **Safari**: Full support (iOS 13.4+)
- **Edge**: Full support

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Fabric.js](http://fabricjs.com/) - Powerful canvas library
- [Papa Parse](https://www.papaparse.com/) - CSV parsing library
- [SheetJS](https://sheetjs.com/) - Excel file processing
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [jsPDF](https://github.com/parallax/jsPDF) - PDF generation

## 📞 Support

For issues, questions, or feature requests:
- Create an issue on GitHub
- Check the troubleshooting guide
- Review the documentation

---

**Built with ❤️ for the developer community**
