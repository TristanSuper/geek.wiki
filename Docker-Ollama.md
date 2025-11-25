# 🐳 Image
* ghcr.io/open-webui/open-webui:ollama

# 🐳 Ports
* 3000:8080

# 🐳 Volumes
* open-webui:/app/backend/data

# 🐳 Première connexion
* sudo docker run -d -p 3000:8080 -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama

