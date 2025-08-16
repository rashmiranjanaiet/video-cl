# LoveLink - Modern Dating Website

A modern dating platform for users aged 16-30 with video chat capabilities, built with React, TypeScript, and Tailwind CSS.

## Features

- 🎯 User profiles and authentication
- 💬 Real-time messaging system
- 📹 Video call integration
- 💰 Subscription system (1 day free trial + $1/month)
- 📱 Responsive design
- 🔒 Safe and secure environment

## Getting Started

### Prerequisites

- Node.js 18 or higher
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

## Deployment

### GitHub Pages

1. Update the `base` property in `vite.config.ts` with your repository name
2. Push your code to the `main` branch
3. Enable GitHub Pages in your repository settings
4. The site will be automatically deployed via GitHub Actions

### Manual Deployment

1. Build the project:
```bash
npm run build
```

2. Deploy the `dist` folder to your hosting provider

## Project Structure

```
src/
├── components/          # React components
│   ├── Header.tsx      # Navigation header
│   ├── Hero.tsx        # Landing page hero
│   ├── ProfileCard.tsx # Profile display cards
│   ├── ChatInterface.tsx # Messaging system
│   ├── VideoCallModal.tsx # Video call interface
│   └── ...
├── data/               # Mock data and types
├── App.tsx            # Main application component
└── main.tsx           # Application entry point
```

## Technologies Used

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Vite** - Build tool
- **Lucide React** - Icons

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.