```bash
#!/bin/bash

# Url list
URLS=("https://proxecto-daw-23-24-api-hnhiv3le2a-od.a.run.app/api/v1" "https://proxecto-daw-23-24-frontend-hnhiv3le2a-od.a.run.app" "https://proxecto-daw-23-24-discord-client-hnhiv3le2a-od.a.run.app" "https://rep1-masternote.alwaysdata.net/backend/api/v1" "https://rep1-masternote.alwaysdata.net/" "100.67.182.114:8080/api/v1" "100.67.182.114:8081")

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No color

# Check url function
check_url() {
    URL=$1
    echo -e "${YELLOW}Checking URL: $URL${NC}"
    RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" $URL)
    if [ "$RESPONSE" -eq 200 ]; then
        echo -e "${GREEN}URL $URL OK (HTTP 200)${NC}"
    else
        echo -e "${RED}URL $URL ERROR (HTTP $RESPONSE)${NC}"
    fi
}

# loop
for URL in "${URLS[@]}"; do
    check_url $URL
done
```

Presentación: [Canva](https://www.canva.com/design/DAGIgjKy45w/U1EEzaB7fPz0ebpGDWUnjQ/edit?utm_content=DAGIgjKy45w&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

Prototipos: [Figma](https://www.figma.com/file/XlZOYGJrZ836MshdTVzDhA/MasterNote-Web-App-Prototype?type=design&node-id=1%3A8&mode=design&t=KnnYLBzUuzHGFlal-1)
