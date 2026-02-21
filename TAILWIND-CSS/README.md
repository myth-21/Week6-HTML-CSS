1. Install Tailwind CSS intelllisense from extensions
2. create new folder and generate package.json ->"npm i -y"
3. Run "npm install tailwindcss @tailwindcss/cli"
4. Create "style.css" and add "@import "tailwindcss"" in it
5. Run the watch command "npx @tailwindcss/cli -i ./style.css -o ./output.css --watch"
6. Create HTML files and add <link href="./output.css" rel="stylesheet"> in head