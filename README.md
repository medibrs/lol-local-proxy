# LoL Local Proxy

A Node.js proxy server that fetches live game data from League of Legends' Local Client API and provides a clean REST endpoint for frontend applications.

## Features

- **Live Game Data**: Fetches real-time game data from LoL's Live Client API
- **CORS Enabled**: Allows browser-based applications to access the proxy
- **Item Gold Calculation**: Automatically loads item prices from Data Dragon API
- **Player Statistics**: Computes KDA ratios, gold estimates, and other player metrics
- **Summoner Spell Mapping**: Maps summoner spells to their proper keys for UI display

## Requirements

- League of Legends client must be running
- You must be in an active game or in spectator mode
- Node.js (v14 or higher)

## Installation

```bash
npm install
```

## Usage

Start the proxy server:

```bash
node proxy.js
```

The server will start on `http://127.0.0.1:4000`

## API Endpoints

### GET /live

Returns live game data with processed player statistics.

**Response Format:**
```json
{
  "gameTimeSeconds": 1234.5,
  "gameTimeMinutes": 20.6,
  "teams": {
    "ORDER": {
      "name": "BLUE",
      "kills": 10,
      "deaths": 5,
      "assists": 8,
      "kdaRatio": 3.6,
      "gold": 45000
    },
    "CHAOS": {
      "name": "RED", 
      "kills": 5,
      "deaths": 10,
      "assists": 6,
      "kdaRatio": 1.1,
      "gold": 38000
    }
  },
  "players": [
    {
      "summonerName": "Player1",
      "riotId": "Player1#1234",
      "champion": "Yasuo",
      "team": "ORDER",
      "position": "MIDDLE",
      "level": 12,
      "kills": 5,
      "deaths": 2,
      "assists": 3,
      "kdaRatio": 4.0,
      "cs": 150,
      "gold": 12000,
      "itemGold": 8500,
      "items": [
        {"id": "3031", "name": "Infinity Edge"},
        {"id": "3072", "name": "The Bloodthirster"}
      ],
      "spell1": "Flash",
      "spell2": "Ignite",
      "spell1Key": "SummonerFlash",
      "spell2Key": "SummonerDot"
    }
  ]
}
```

## Gold Calculation

The proxy provides two types of gold calculations:

1. **Item Gold**: Exact gold value based on current items (fetched from Data Dragon API)
2. **Estimated Total Gold**: Approximation including:
   - Item gold (exact)
   - CS gold (~21.5 gold per CS)
   - Kill/assist gold (300g per kill, 150g per assist)
   - Ambient gold (~1.2 gold per second)

## Technical Details

- **Live Client Data Source**: `https://127.0.0.1:2999/liveclientdata/allgamedata`
- **Data Dragon Version**: 15.23.1 (for item prices)
- **Server Port**: 4000
- **Dependencies**: Express, CORS

## Error Handling

The proxy will return HTTP 500 errors if:
- League of Legends client is not running
- Not in an active game
- Network issues fetching data

## Development

The server loads item prices from Data Dragon API on startup. This may take a few seconds on first run.

## License

ISC
