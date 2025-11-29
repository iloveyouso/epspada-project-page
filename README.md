# ESPADA: Execution Speedup via Spatially Aware Demonstration Downsampling

ESPADA accelerates slow imitation learning by using a VLM-LLM pipeline with 3D gripper-object relations to semantically segment demonstrations, only speeding up non-critical phases. This achieves approximately a 2x execution speedup while maintaining or improving task success, making robot control more efficient.

## Getting Started

### Prerequisites
- Node.js (v14 or higher recommended)
- npm

### Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/your-username/espada.git
cd espada
npm install
```

### Run Locally
Start the development server:
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:5173` (or the port shown in the terminal).

### Build for Production
Build the project for deployment:
```bash
npm run build
```
The output will be in the `dist/` directory.

## Deployment

This project is set up to be easily deployed on static hosting services like Vercel, Netlify, or GitHub Pages.

1.  Push your code to a git repository (GitHub, GitLab, etc.).
2.  Connect your repository to your hosting provider.
3.  The provider should automatically detect the `package.json` and run `npm install` and `npm run build`.
4.  Set the output directory to `dist`.

## Credits

This website is based on the [Nerfies](https://nerfies.github.io) project page template.