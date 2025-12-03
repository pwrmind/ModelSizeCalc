# ModelSizeCalc - Model Size Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple.svg)](https://getbootstrap.com/)
[![D3.js](https://img.shields.io/badge/D3.js-v7-orange.svg)](https://d3js.org/)

A single-page application (SPA) calculator for estimating neural network model size and parameters for brain.js library.

## 🌟 Features

### 📊 **Model Architecture Builder**
- **Interactive layer management**: Add/remove hidden layers dynamically
- **Real-time parameter calculation**: Automatically computes parameters as you modify the network
- **Visual feedback**: Color-coded layers (input/green, hidden/orange, output/red)

### 🧮 **Advanced Calculations**
- **Accurate parameter counting**: Uses formula `(neurons_layer_A + 1) × neurons_layer_B`
- **Size estimation**: Calculates raw data size and JSON file size with overhead
- **Detailed breakdown**: Shows parameter distribution between each layer pair

### 📈 **Visualizations**
- **Interactive charts**: D3.js pie chart showing parameter distribution
- **Progress visualization**: Visual representation of each layer's contribution
- **Size comparison**: Compare estimated model size with common file types

### ⚙️ **Customization**
- **JSON overhead adjustment**: Slider for JSON formatting overhead (1.5x to 3.0x)
- **Precision selection**: Choose between Float32 (4 bytes) and Float64 (8 bytes)
- **Example configurations**: Preloaded example for quick testing

## 🚀 Live Demo

[Add your GitHub Pages link here]

## 🛠️ Tech Stack

- **Frontend Framework**: Alpine.js (reactive state management)
- **UI Framework**: Bootstrap 5.3 (responsive design)
- **Visualization**: D3.js v7 (interactive charts)
- **Icons**: Font Awesome 6.4
- **Fonts**: Google Fonts (Roboto & Open Sans)
- **Deployment**: Single HTML file, no build step required

## 📦 Installation

### Option 1: Direct Use
Simply open `index.html` in any modern web browser.

### Option 2: Local Development
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/brainjs-model-calculator.git
   ```

2. Navigate to the project directory:
   ```bash
   cd brainjs-model-calculator
   ```

3. Open `index.html` in your browser.

### Option 3: GitHub Pages
1. Fork this repository
2. Go to repository Settings → Pages
3. Set source to "main" branch
4. Your calculator will be available at `https://yourusername.github.io/brainjs-model-calculator`

## 🎯 Usage

### 1. Define Network Architecture
- **Input Layer**: Set the number of input features
- **Hidden Layers**: Add/remove and configure hidden layers
- **Output Layer**: Set the number of output neurons

### 2. Adjust Calculation Settings
- **JSON Overhead Factor**: Adjust for JSON metadata and formatting (1.5x to 3.0x)
- **Number Precision**: Select Float32 (4 bytes) or Float64 (8 bytes) per parameter

### 3. Analyze Results
- **Total Parameters**: Shows total weights + biases
- **File Size Estimation**: Raw data vs JSON file size
- **Detailed Breakdown**: Parameter distribution between layers

### 4. Export Configuration
Click "Export Configuration" to copy the current network architecture to clipboard.

## 📝 Formula Reference

### Parameter Calculation
```
Parameters between Layer A and Layer B = (Neurons_A + 1) × Neurons_B
```

### Size Estimation
```
Raw Data Size = Total Parameters × Bytes Per Parameter
Final JSON Size = Raw Data Size × JSON Overhead Factor
```

### Example Calculation
For a network with:
- Input: 10 neurons
- Hidden: 20 neurons
- Output: 1 neuron

```
Parameters:
(10 + 1) × 20 = 220 (input → hidden)
(20 + 1) × 1 = 21 (hidden → output)
Total: 241 parameters

Size (Float32, 2.0x overhead):
Raw: 241 × 4 bytes = 964 bytes
JSON: 964 × 2.0 = 1,928 bytes (~1.9 KB)
```

## 🏗️ Project Structure

```
brainjs-model-calculator/
│
├── index.html              # Complete SPA (HTML, CSS, JavaScript)
├── README.md               # This documentation
├── LICENSE                 # MIT License
│
└── assets/                 # (Optional) For future extensions
    ├── screenshots/
    └── examples/
```

## 📱 Features in Detail

### Interactive Layer Management
- **Add Layers**: Click "+ Add Hidden Layer" to insert new hidden layers
- **Remove Layers**: Click trash icon on any hidden layer to remove it
- **Adjust Neurons**: Use number inputs to change neurons per layer

### Real-time Updates
- All calculations update immediately as you type
- Charts and visualizations refresh automatically
- Size estimates adjust with overhead factor changes

### Responsive Design
- Works on desktop, tablet, and mobile devices
- Adaptive layout for different screen sizes
- Touch-friendly controls on mobile

### Visual Feedback
- **Color Coding**: Layers use distinct colors for easy identification
- **Progress Bars**: Show percentage contribution of each connection
- **Comparison Scale**: Compare model size with familiar file types

## 🧪 Example Use Cases

### 1. **Model Planning**
Before training, estimate if your model will fit within memory constraints.

### 2. **Optimization**
Identify which layers contribute most to model size for potential pruning.

### 3. **Education**
Understand how network architecture affects parameter count and model size.

### 4. **Brain.js Development**
Plan model architectures that balance accuracy with deployability.

## 🔧 Development

### Prerequisites
- Modern web browser (Chrome 90+, Firefox 88+, Safari 14+)
- Code editor (VS Code, Sublime Text, etc.)
- Basic understanding of HTML/CSS/JavaScript

### File Structure Notes
The entire application is contained within `index.html`:
- **CSS**: Embedded in `<style>` tags
- **JavaScript**: Embedded in `<script>` tags
- **Dependencies**: Loaded via CDN in `<head>`

### Extending the Calculator

#### Adding New Features
1. **New Calculation Methods**: Extend the `calculator()` function in Alpine.js
2. **Additional Visualizations**: Add new D3.js charts with unique IDs
3. **Export Formats**: Implement JSON/CSV export functionality

#### Custom Styling
Modify the CSS in the `<style>` section to match your branding.

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Report Bugs**: Open an issue with detailed bug description
2. **Suggest Features**: Propose new features or improvements
3. **Submit Pull Requests**:
   - Fork the repository
   - Create a feature branch
   - Make your changes
   - Submit a pull request

### Development Guidelines
- Maintain single-file structure
- Use ES6+ JavaScript features
- Ensure mobile responsiveness
- Add comments for complex logic

## 📊 Performance

- **Zero Dependencies**: All libraries loaded via CDN
- **Fast Loading**: Single HTML file, minimal network requests
- **Client-side Only**: No server required, works offline
- **Small Footprint**: ~50KB total transfer size

## 🎨 Design Philosophy

1. **Simplicity**: One file, no build process
2. **Clarity**: Intuitive interface with visual feedback
3. **Accuracy**: Precise calculations following brain.js conventions
4. **Utility**: Practical tool for real-world brain.js development

## 📚 Related Resources

- [brain.js Documentation](https://brain.js.org/)
- [D3.js Gallery](https://observablehq.com/@d3/gallery)
- [Bootstrap Components](https://getbootstrap.com/docs/5.3/components/)
- [Alpine.js Examples](https://alpinejs.dev/examples)

## 🙏 Acknowledgments

- **Brain.js Team** for creating an accessible neural network library
- **D3.js Community** for powerful visualization tools
- **Bootstrap Team** for responsive UI components
- **Font Awesome** for beautiful icons

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📧 Contact

- **GitHub Issues**: [Report bugs or request features](https://github.com/yourusername/brainjs-model-calculator/issues)
- **Email**: your.email@example.com

## ⭐ Support

If you find this project useful, please give it a star on GitHub!

---

**Built with ❤️ for the brain.js community**

*Last updated: April 2024*
