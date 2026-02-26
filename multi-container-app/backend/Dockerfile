# Base Image
FROM node:18-alpine

# Set Working Directory
WORKDIR /app

# Copy package.json
COPY package*.json ./

# Install Dependencies
RUN npm install

# Copy App Code
COPY . .

# Expose Port
EXPOSE 5000

# Start Application
CMD ["npm", "start"]