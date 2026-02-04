# Challan PDF Generator API

A modern FastAPI-based application for generating student challan (fee receipt) PDFs with MongoDB integration.

## Features

✨ **Core Features:**
- 📄 Generate professional student challan PDFs
- 🗄️ MongoDB database integration for record management
- 🔄 RESTful API endpoints for CRUD operations
- 📋 Template-based PDF generation with customizable coordinates
- ✅ Email validation for student records
- 🚀 Fast and scalable with FastAPI and Uvicorn
- 📡 CORS support for cross-origin requests
- 📚 Interactive Swagger UI documentation

## Tech Stack

- **Backend Framework:** FastAPI 0.104.1
- **Server:** Uvicorn 0.24.0
- **Database:** MongoDB
- **PDF Generation:** ReportLab 4.0.7, PyPDF2 3.0.1
- **Data Validation:** Pydantic 2.5.3
- **Configuration:** python-dotenv 1.1.1
- **Python Version:** 3.8+

## Installation

### Prerequisites
- Python 3.8 or higher
- MongoDB instance running
- Git

### Setup Instructions

1. **Clone the repository:**
```bash
git clone https://github.com/Mair-cpu/Chalan-pdf-Generator.git
cd Chalan-pdf-Generator
```

2. **Create a virtual environment:**
```bash
python -m venv venv

# On Windows:
venv\Scripts\activate

# On macOS/Linux:
source venv/bin/activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Configure environment variables:**
Create a `.env` file in the project root:
```env
MONGO_URL=mongodb://localhost:27017/challan_db
```

5. **Run the application:**
```bash
python main.py
```

The API will be available at `http://localhost:8000`

## API Endpoints

### Health & Information
- **GET** `/` - API information and available endpoints
- **GET** `/health` - Health check endpoint

### PDF Generation
- **POST** `/generate-pdf` - Generate student challan PDF
  - Request body: ChallanSchema
  - Returns: PDF file

- **GET** `/generate-pdf-sample` - Generate a sample PDF

### Challan Management
- **POST** `/create-challan` - Create a new challan record in database
  - Request body: ChallanSchema
  - Returns: Created record ID

- **GET** `/list-challans` - List all challan records
  - Returns: Array of challan records

- **DELETE** `/delete-challan` - Delete challan record by email
  - Query parameter: `email`
  - Returns: Deletion confirmation

## ChallanSchema Fields

```json
{
  "challan_no": "CH-101",
  "student_name": "Adeel Ahmed",
  "roll_number": "232201010",
  "class_name": "BSCS-5-A",
  "email": "adeelahmed@example.com",
  "expiry_date": "2025-05-20",
  "status": "pending",
  "created_at": "2025-12-28T15:30:00"
}
```

## Configuration

### PDF Coordinates
Edit `config.py` to customize PDF field positions:
```python
COORDINATES = {
    "challan_no": {"y": 571, "x_positions": [75, 350, 625]},
    "student_name": {"y": 540, "x": 80},
    # ... more fields
}
```

### API Settings
- `API_TITLE`: PDF Generator API
- `API_VERSION`: 1.0.0
- `API_HOST`: 0.0.0.0
- `API_PORT`: 8000
- `TEMPLATE_PDF_PATH`: new_pdf.pdf

## Usage Examples

### Generate PDF via cURL
```bash
curl -X POST http://localhost:8000/generate-pdf \
  -H "Content-Type: application/json" \
  -d '{
    "challan_no": "CH-001",
    "student_name": "John Doe",
    "roll_number": "232201001",
    "class_name": "BSCS-5-A",
    "email": "john@example.com",
    "expiry_date": "2025-12-31"
  }'
```

### Access Swagger UI
Navigate to: `http://localhost:8000/docs`

### Create Challan Record
```bash
curl -X POST http://localhost:8000/create-challan \
  -H "Content-Type: application/json" \
  -d '{
    "challan_no": "CH-001",
    "student_name": "Jane Doe",
    "roll_number": "232201002",
    "class_name": "BSCS-5-A",
    "email": "jane@example.com",
    "expiry_date": "2025-12-31"
  }'
```

## File Structure

```
Chalan-pdf-Generator/
├── main.py                 # FastAPI application entry point
├── config.py               # Configuration settings
├── models.py               # Pydantic data models
├── pdf_generator.py        # PDF generation logic
├── utils.py                # Utility functions
├── requirements.txt        # Python dependencies
├── dockerfile              # Docker configuration
├── vercel.json            # Vercel deployment config
├── .env                   # Environment variables (create this)
├── new_pdf.pdf            # PDF template
├── generated_pdfs/        # Output directory for generated PDFs
└── README.md              # This file
```

## Deployment

### Docker
```bash
docker build -t challan-pdf-generator .
docker run -p 8000:8000 -e MONGO_URL="mongodb://..." challan-pdf-generator
```

### Vercel
The project includes `vercel.json` for deployment to Vercel.

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URL` | MongoDB connection string | Required |
| `PORT` | Server port | 8000 |

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Verify `MONGO_URL` in `.env` file
- Check MongoDB credentials

### PDF Template Not Found
- Ensure `new_pdf.pdf` exists in project root
- Verify `TEMPLATE_PDF_PATH` in config.py

### Email Validation Error
- Install email-validator: `pip install email-validator`
- Ensure email format is valid (user@domain.com)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or suggestions, please open an issue on GitHub or contact the maintainers.

---

**Built with ❤️ by Mair-cpu**

Happy Challan Generation! 📄✨
