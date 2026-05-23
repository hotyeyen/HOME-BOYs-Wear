from pathlib import Path
from zipfile import ZipFile

base = Path("/mnt/data/home_boys_wear")

readme_content = """# HOME BOYs wear

HOME BOYs wear is a modern fashion website designed for selling stylish clothes, shorts, and streetwear.

## Features
- Responsive homepage
- Fashion product showcase
- Modern and clean design
- Mobile-friendly layout
- Clothing and shorts collection

## Files Included
- index.html → Main website page
- style.css → Website styling
- README.md → Project information

## How to View the Website
1. Extract the ZIP file
2. Open the folder
3. Double-click `index.html`

## Future Improvements
- Add shopping cart
- Add payment integration
- Add product database
- Add login/signup system

## Brand
HOME BOYs wear focuses on trendy urban fashion and everyday style.

© 2026 HOME BOYs wear
"""

(base / "README.md").write_text(readme_content)

zip_path = "/mnt/data/HOME_BOYs_wear_website_updated.zip"
with ZipFile(zip_path, 'w') as zipf:
    for file in base.iterdir():
        zipf.write(file, arcname=file.name)

print("README.md added and updated ZIP created.")
print(zip_path)
