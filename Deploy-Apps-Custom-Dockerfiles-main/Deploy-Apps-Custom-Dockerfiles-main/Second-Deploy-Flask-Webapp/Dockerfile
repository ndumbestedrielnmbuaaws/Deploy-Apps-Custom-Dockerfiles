# Use Node.js version 14 as the base image
FROM node:14

# Set the working directory inside the container
WORKDIR /app

# Copy package.json to the container (needed for npm install)
COPY package.json .

# Install dependencies listed in package.json
RUN npm install

# Copy the rest of the application code into the container
COPY . .

# Expose port 80 so the container can be accessed externally
EXPOSE 80

# Define the command to run the app when the container starts
CMD [ "node", "server.js" ]
