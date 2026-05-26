# stylemuse
Another version of you with a style 
{
  "name": "stylemuse",
  "version": "1.0.0",
  "description": "AI-powered luxury styling assistant with real-time skin tone & face shape analysis",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "start": "turbo run start",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "type-check": "turbo run type-check"
  },
  "dependencies": {
    "typescript": "^5.3.3",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "next": "^14.0.0",
    "react-native": "^0.72.0",
    "expo": "^50.0.0",
    "@tensorflow/tfjs": "^4.11.0",
    "@tensorflow-models/coco-ssd": "^2.2.3",
    "@tensorflow-models/body-pix": "^2.2.0",
    "axios": "^1.6.0",
    "zustand": "^4.4.0",
    "tailwindcss": "^3.3.6",
    "framer-motion": "^10.16.0",
    "react-camera-pro": "^4.3.0",
    "tesseract.js": "^5.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/node": "^20.0.0",
    "@types/react-native": "^0.72.0",
    "turbo": "^1.10.0"
  },
  "workspaces": [
    "apps/web",
    "apps/mobile",
    "packages/shared",
    "packages/ai-engine",
    "packages/design-system"
  ]
}
