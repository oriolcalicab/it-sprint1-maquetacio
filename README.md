# Your Project Name

>Pastisseria la Vall

## Description

This website is an online store for a neighborhood bakery. It was created at the client's request to sell their products online. It includes a menu to view services and contact the bakery, a photo gallery of the products, and advertisements for special offers.


## Preview

<!-- Add a screenshot or GIF of your project here -->
![Project preview](src/assets/img/screenshot-la-vall.png)


## Project Structure

```
/
├── index.html        # Home page
├── package.json      #Configuring scripts and dependencies
├── src/
│   ├── css/
│   │   └── style.css   # CSS styles
│   └── assets/
│       ├── img/        # Project images
│       └── icons/      # Icons
├── recommendations/    # Best practices documentation
├── .gitignore
└── README.md
```
This project has a particular git branching strategy, so eachiteration should be developed on a separate  feature-branch. Each branch should maintain a separated README.md file with specific instructions related to the tecnologies used in that iteration. The sugestion for the branch structure in this project is:

```
/
└── main
    └── develop
        ├── vainilla-iteration 
            ├── feature/navbar
            ├── feature/footer
            ├── feature/form
            ├── feature/desktop-styling
            └── feature/...
        ├── sass-iteration
            └── feature/...
        └── tailwind-iteration               // Remember to use npm o pnpm to develop easy and faster in this iteration. Also remember add to the .gitignore the node-modules folder
            └── feature/...

```
## BECAREFUL!
From this section of the readme you shuld to write in base on the tecnology context selected.

## Technologies Used

- **HTML5** - Semantic structure
- **CSS3** - Styles and responsive design
- **Tailwind** - Styling library (just add this )
- **NPM/PNPM** - Package and dependency management
- **GitHub Pages** (optional) - Deployment

## Installation and Execution

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- A code editor (recommended: VS Code)
- Node.js installed (required for Tailwind). 
- Git installed (optional but recommended)

### Steps to run the project

1. **Clone the repository** (or download the ZIP):
```bash
git clone https://github.com/oriolcalicab/it-sprint1-maquetacio
```

2. **Navigate to the project folder**:
```bash
cd it-sprint1-maquetacio

```
3. **Install dependencies:**:
```bash
npm install

```
4. **Open the HTML file in your browser**:
   - Option 1: Double-click on `index.html`
   - Option 2: Use Live Server in VS Code (recommended)

### Using Live Server in VS Code (recommended)

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Usage

Customize the project by editing:
- `index.html` - Modify content and structure
- `src/css/style.css` - Change styles and colors
- `src/assets/` - Add your own images and icons

## Contributors

- **Oriol Cali** - [Your GitHub](https://github.com/oriolcalicab)
- _Add other contributors here if any_

## License

This project is under the MIT License - see the [LICENSE](LICENSE) file for more details.

---

If you liked this project, give it a star on GitHub
