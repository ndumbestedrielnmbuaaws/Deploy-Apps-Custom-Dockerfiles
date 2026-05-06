# Use Node.js version 14 as the base image
FROM node:14

# Set the working directory inside the container
WORKDIR /app

# Switch to root user inside the container
USER root

# Copy package.json to the container (needed for npm install)
COPY package.json .

# Install dependencies listed in package.json
RUN npm install

# Copy the rest of the application code into the container
COPY . .

# Expose port 80 so the container can be accessed externally
EXPOSE 80

# Set environment variables
ENV application_name = client_feedback_app
ENV compliance       = nist

# Add metadata labels to the container
LABEL environment    = "development"
LABEL container_user = "root"

# Define a health check for the container
# Runs node healthcheck.js every 12s, with a 12s timeout, starting after 30s
HEALTHCHECK --interval=12s --timeout=12s --start-period=30s \  
    CMD node healthcheck.js

# Define the command to run the app when the container starts
CMD [ "node", "server.js" ]
