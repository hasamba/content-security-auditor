# 🛡️ Content Security Auditor

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen)](https://hasamba.github.io/content-security-auditor/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Verify the safety of resources before sharing them with your audience**

A comprehensive web application that helps content creators in cybersecurity, IT, and technology fields perform quick security assessments on the resources they plan to share, reducing the risk of promoting unsafe content.

## 🚀 Features

### Multi-Source Security Analysis
- **URL Security Scanner** - VirusTotal integration, URLVoid analysis, Safe Browsing checks
- **GitHub Repository Assessment** - Repository health, community trust metrics, activity analysis
- **SSL Certificate Analysis** - Certificate validity and issuer verification
- **Domain Intelligence** - WHOIS information, domain age, TLD safety

### Content Creator Tools
- **Risk Level Classification** - Safe, Caution, High Risk, Unknown ratings
- **Batch Processing** - Analyze multiple URLs simultaneously
- **Audit History** - Track previously checked resources with timestamps
- **Export Functionality** - Generate audit reports (JSON format)
- **Security Score** - Overall safety rating with detailed breakdown

### User Experience
- **Dark Theme** - Professional, easy-on-eyes interface
- **Responsive Design** - Works perfectly on desktop and mobile
- **Local Storage** - No backend required, all data stored securely in browser
- **Real-time Progress** - Visual feedback during batch analysis

## 🎯 Target Audience

- Cybersecurity content creators and educators
- IT trainers and technology YouTubers/bloggers
- DFIR professionals sharing tools and resources
- Privacy advocates and automation specialists
- Anyone who shares digital resources with an audience

## 🛠️ Usage

1. **Single URL Analysis**
   - Enter any URL in the main input field
   - Click "Analyze URL" for instant security assessment
   - View detailed breakdown of security checks

2. **Batch Analysis**
   - Paste multiple URLs (one per line) in the batch input
   - Click "Analyze Batch" to process all URLs
   - Monitor real-time progress with visual feedback

3. **Configuration**
   - Add your VirusTotal API key for enhanced analysis
   - Toggle specific security checks on/off
   - All settings saved locally in your browser

4. **History & Export**
   - View analysis history with timestamps and scores
   - Export complete audit trail for compliance
   - Clear history when needed

## 🔧 Technical Details

- **Frontend**: Pure HTML5, CSS3, JavaScript (no frameworks)
- **APIs**: VirusTotal v3, GitHub API v4, Google Safe Browsing v4
- **Storage**: LocalStorage (no backend required)
- **Deployment**: GitHub Pages compatible

## 🚀 Live Demo

Visit the live application: **[https://hasamba.github.io/content-security-auditor/](https://hasamba.github.io/content-security-auditor/)**

## 🔒 Privacy & Security

- **No backend storage** - All data remains in your browser
- **API key management** - User provides own API keys for enhanced features
- **Rate limiting** - Respects API quotas with user feedback
- **CORS compliant** - Proper cross-origin request handling

## 📊 Security Scoring Algorithm

The overall security score is calculated using weighted factors:

```
Overall Score = (
  URL_Safety_Checks * 0.4 +
  GitHub_Repository_Health * 0.3 +
  SSL_Certificate_Validity * 0.2 +
  Domain_Intelligence * 0.1
)

Risk Levels:
- Safe: 80-100 points (Green)
- Caution: 60-79 points (Orange)  
- High Risk: 0-59 points (Red)
- Unknown: Insufficient data (Gray)
```

## 🤝 Contributing

This tool was built to help the cybersecurity and content creation community. Feel free to:

- Report bugs or suggest improvements
- Submit pull requests with enhancements
- Share feedback on additional security checks needed

## 📝 License

MIT License - feel free to use, modify, and distribute as needed.

## ⚡ Quick Start

No installation required! Simply:

1. Visit [https://hasamba.github.io/content-security-auditor/](https://hasamba.github.io/content-security-auditor/)
2. Enter a URL you want to verify
3. Get instant security analysis
4. Share confidently with your audience

---

**Built for content creators, by content creators** 🛡️

*Stay safe, share smart.*