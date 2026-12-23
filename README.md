# Rajasthan_bazzar_ecom_site-
Full-stack Django e-commerce platform for regional Rajasthan groceries and cultural staples, featuring product variants, cart and checkout workflows, recipe blogs, and an admin management dashboard.
# Rajasthan Bazaar (`rajasthan_grocery`)

**Rajasthan Bazaar** is a full-stack Django e-commerce web application designed to connect regional vendors and local producers with customers online. It bridges traditional regional retail with modern 24/7 digital shopping—offering authentic cultural staples, groceries, and transparent pricing in one platform.

## Key Features
- **Product Catalog & Variants:** Browse regional groceries and cultural staples with support for multiple product variants and real-time stock tracking.
- **User Authentication:** Complete registration, login, and secure session management.
- **Cart & Checkout Workflow:** Smooth shopping cart management, accurate order processing, and streamlined checkout.
- **Recipe Blog:** Dedicated recipe blog pages showcasing regional dishes linked with store ingredients.
- **Admin Dashboard:** Centralized management for inventory sync, product updates, and order monitoring.

## Tech Stack
- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite (default Django setup)
- **Tools & Documentation:** Visual Studio Code, UML/Sequence Diagrams (draw.io), Test Case Reports

## Getting Started

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/rajasthan_grocery.git
cd rajasthan_grocery

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations and start the development server
python manage.py migrate
python manage.py runserver
