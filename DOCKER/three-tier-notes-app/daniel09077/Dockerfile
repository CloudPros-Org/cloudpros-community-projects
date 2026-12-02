#base image using python 3.13-alpine
FROM python:3.13-alpine AS builder
WORKDIR /app 
#install build dependencies 
COPY requirements.txt . 
#install the dependencies from requirements.txt
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.13-alpine AS runtime
RUN apk add --no-cache curl
WORKDIR /app
ENV  PYTHONDONTWRITEBYTECODE=1   
#prevent Python from buffering stdout and stderr
ENV  PYTHONUNBUFFERED=1  
#creates a new user named appuser and sets the ownership of the /app directory to that user
RUN adduser -D appuser
USER appuser
COPY --from=builder /install /usr/local/
COPY --chown=appuser:appuser /app .
#open ports 8000 internally and externally for the container    
EXPOSE 8000 
#run the uvicorn server 
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"] 
