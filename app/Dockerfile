# Use the Python 3.12 slim image as the base for a small footprint
FROM python:3.12-slim

# Set the working directory inside the container
WORKDIR /code

# Copy the requirements file from the /app folder to install dependencies
COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the shared module and the app code into the container
# This allows the app to import from /shared/models.py
COPY shared/ ./shared/
COPY app/ .

# The app listens on the port defined by the PORT environment variable (default 8080)
EXPOSE 8080

# Run the application
# Assuming main.py is your entry point; update if it's different (e.g., app.py)
CMD ["python", "app.py"]