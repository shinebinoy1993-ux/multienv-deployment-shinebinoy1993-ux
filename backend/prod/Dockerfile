
# Use Python base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Prevent Python from generating bytecode
ENV PYTHONDONTWRITEBYTECODE=1

# Enable unbuffered Python output
ENV PYTHONUNBUFFERED=1

# Copy dependency file
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source code
COPY . .

# Expose production backend port
EXPOSE 3002

# Start production Flask application
CMD ["python", "app.py"]
