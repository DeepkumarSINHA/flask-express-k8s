# 1. Base image (Python runtime)
FROM python:3.10-slim

# 2. Set working directory inside container
WORKDIR /app

# 3. Copy dependency file
COPY app/requirements.txt .

# 4. Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 5. Copy application code
COPY app/ .

# 6. Expose Flask port
EXPOSE 5000

# 7. Run Flask app
CMD ["python", "app.py"]
