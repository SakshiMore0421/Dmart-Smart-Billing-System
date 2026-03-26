🛒 Dmart Smart Billing System
📌 Project Overview
Dmart Smart Billing System is a web-based self-checkout application developed using Flask. It allows users to scan product barcodes, automatically add items to a cart, and generate a final bill with invoice support.

The system is designed to reduce checkout time, eliminate long billing queues, and provide a seamless retail experience.

🚀 Features
📷 Barcode/QR Code Scanner (Camera-based)
🛍️ Dynamic Cart Management
💰 Real-Time Billing Calculation
🧾 PDF Invoice Generation
🌐 Clean Web Interface (HTML, CSS, JS)
⚡ Fast and Lightweight Flask Backend
🧩 Modules
Main Application (app.py)

Handles routing, API calls, and server logic using Flask
Product Module (products.py)

Stores and retrieves product details based on barcode
Scanner Module (scanner.html + scanner.js)

Accesses camera and scans product barcodes
Cart Module (cart.html + cart.js)

Displays selected items and manages cart operations
Checkout Module (checkout.html + checkout.js)

Handles final billing and checkout process
Invoice Module (pdf_invoice.py + invoice.html)

Generates downloadable PDF invoices
🛠️ Tech Stack
Frontend:

HTML5
CSS3
JavaScript
Backend:

Python
Flask Framework
Other Libraries:

PDF generation (report libraries used in pdf_invoice.py)
📂 Project Structure
Dmart/
│── app.py                 # Main Flask application
│── products.py            # Product database logic
│── pdf_invoice.py         # Invoice generation logic
│── requirement.txt        # Dependencies
│
├── templates/             # HTML Pages
│   ├── index.html
│   ├── scanner.html
│   ├── cart.html
│   ├── checkout.html
│   └── invoice.html
│
├── static/
│   ├── css/               # Styling files
│   └── js/                # JavaScript logic
│
└── __pycache__/           # Compiled files

⚙️ Installation & Setup
1. Clone the Project
git clone <your-repo-link>
cd Dmart
2. Install Dependencies
pip install -r requirement.txt
3. Run the Application
python app.py
4. Open in Browser
http://127.0.0.1:5000

📸 Application Flow
User opens the homepage
Scans products using camera
Items are added to cart dynamically
User proceeds to checkout
Final bill is generated
PDF invoice is available for download

🎯 Objectives
Automate retail billing process
Reduce waiting time at checkout counters
Improve user convenience
Enable self-service shopping

🔮 Future Enhancements
Online payment integration (UPI / Cards)
Admin dashboard for inventory management
Database integration (MySQL / MongoDB)
Multi-user authentication system
AI-based product recognition

⚠️ Requirements
Python 3.x
Webcam-enabled device
Modern browser (Chrome recommended)

👨‍💻 Author
Developed as part of an academic/project-based implementation of a smart retail billing system.

📄 License
This project is developed for educational purposes and can be modified or extended.