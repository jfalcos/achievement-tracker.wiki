# Steam Web APIs Documentation

Welcome to the Steam Web APIs documentation. This guide provides comprehensive information on using Steam's web APIs to access game ownership data and achievements for users. All APIs are accessed via HTTP requests with specific query parameters.

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [GetOwnedGames](#getownedgames)
  - [GetUserStatsForGame](#getuserstatsforgame)
  - [GetSchemaForGame](#getschemaforgame)
- [Usage Examples](#usage-examples)
  - [Using cURL](#using-curl)
    - [GetOwnedGames](#getownedgames-1)
    - [GetUserStatsForGame](#getuserstatsforgame-1)
    - [GetSchemaForGame](#getschemaforgame-1)
  - [Using JavaScript (Fetch API)](#using-javascript-fetch-api)
- [Response Structure](#response-structure)
  - [Common Parameters](#common-parameters)
  - [GetOwnedGames Response](#getownedgames-response)
  - [GetUserStatsForGame Response](#getuserstatsforgame-response)
  - [GetSchemaForGame Response](#getschemaforgame-response)
- [Error Handling](#error-handling)
- [Additional Resources](#additional-resources)

## Overview

Steam provides a set of Web APIs that allow developers to retrieve information about users' game libraries and achievements. These APIs can be integrated into applications to display personalized game data, track achievements, and enhance user engagement.

The primary APIs covered in this documentation are:

- **GetOwnedGames**: Retrieves a list of games owned by a user.
- **GetUserStatsForGame**: Retrieves a list of achievements for a specific game and user.
- **GetSchemaForGame**: Retrieves detailed information about a game's achievements, including icons and descriptions.

All APIs require specific query parameters to authenticate and identify the user and game.

## Authentication

All Steam Web APIs require the following query parameters for authentication and identification:

- `appid`: The unique identifier for the Steam application (game).
- `key`: Your Steam Web API key. You can obtain this from the [Steam Community Developer](https://steamcommunity.com/dev) page.
- `steamid`: The unique identifier for the Steam user.

**Ensure you keep your API key secure and do not expose it in client-side code.**

## API Endpoints

### GetOwnedGames

Retrieves a list of games owned by a specified user.

- **Endpoint**: `http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/`
- **Method**: `GET`

#### Query Parameters:

- `appid` (required): Your Steam Web API key.
- `steamid` (required): The Steam ID of the user.
- `format` (optional): Response format (`json` or `xml`). Default is `json`.

#### Example Request:

```bash
http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=YOUR_API_KEY&steamid=USER_STEAM_ID&format=json
Example Response:
json
{
  "response": {
    "game_count": 2,
    "games": [
      {
        "appid": 440,
        "name": "Team Fortress 2",
        "playtime_forever": 12345
      },
      {
        "appid": 570,
        "name": "Dota 2",
        "playtime_forever": 67890
      }
    ]
  }
}
GetUserStatsForGame
Retrieves a list of achievements for a specific game and user.

Endpoint: http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/
Method: GET
Query Parameters:
appid (required): The Steam application ID of the game.
key (required): Your Steam Web API key.
steamid (required): The Steam ID of the user.
format (optional): Response format (json or xml). Default is json.
Example Request:
bash
http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/?appid=440&key=YOUR_API_KEY&steamid=USER_STEAM_ID&format=json
Example Response:
json
{
  "playerstats": {
    "steamID": "USER_STEAM_ID",
    "gameName": "Team Fortress 2",
    "achievements": [
      {
        "apiname": "ACH_WIN_ONE_GAME",
        "achieved": 1,
        "unlocktime": 1609459200
      },
      {
        "apiname": "ACH_WIN_100_GAMES",
        "achieved": 0,
        "unlocktime": 0
      }
    ]
  }
}
GetSchemaForGame
Retrieves detailed information about a game's achievements, including icons and descriptions.

Endpoint: http://api.steampowered.com/ISteamUserStats/GetSchemaForGame/v0002/
Method: GET
Query Parameters:
appid (required): The Steam application ID of the game.
key (required): Your Steam Web API key.
format (optional): Response format (json or xml). Default is json.
Example Request:
bash
http://api.steampowered.com/ISteamUserStats/GetSchemaForGame/v0002/?appid=440&key=YOUR_API_KEY&format=json
Example Response:
json
{
  "game": {
    "gameName": "Team Fortress 2",
    "availableGameStats": {
      "achievements": [
        {
          "name": "ACH_WIN_ONE_GAME",
          "displayName": "Win One Game",
          "description": "Win one game in Team Fortress 2.",
          "icon": "http://media.steampowered.com/steamcommunity/public/images/apps/440/achievement_icon_1.png",
          "icongray": "http://media.steampowered.com/steamcommunity/public/images/apps/440/achievement_icon_gray_1.png"
        },
        {
          "name": "ACH_WIN_100_GAMES",
          "displayName": "Win 100 Games",
          "description": "Win 100 games in Team Fortress 2.",
          "icon": "http://media.steampowered.com/steamcommunity/public/images/apps/440/achievement_icon_2.png",
          "icongray": "http://media.steampowered.com/steamcommunity/public/images/apps/440/achievement_icon_gray_2.png"
        }
      ]
    }
  }
}
Usage Examples
Using cURL
GetOwnedGames
bash
curl "http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=YOUR_API_KEY&steamid=USER_STEAM_ID&format=json"
GetUserStatsForGame
bash
curl "http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/?appid=440&key=YOUR_API_KEY&steamid=USER_STEAM_ID&format=json"
GetSchemaForGame
bash
curl "http://api.steampowered.com/ISteamUserStats/GetSchemaForGame/v0002/?appid=440&key=YOUR_API_KEY&format=json"
Using JavaScript (Fetch API)
javascript
const apiKey = 'YOUR_API_KEY';
const steamId = 'USER_STEAM_ID';
const appId = 440;

// Get Owned Games
fetch(`http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=${apiKey}&steamid=${steamId}&format=json`)
  .then(response => response.json())
  .then(data => console.log('Owned Games:', data));

// Get User Stats for Game
fetch(`http://api.steampowered.com/ISteamUserStats/GetUserStatsForGame/v0002/?appid=${appId}&key=${apiKey}&steamid=${steamId}&format=json`)
  .then(response => response.json())
  .then(data => console.log('User Stats:', data));

// Get Schema for Game
fetch(`http://api.steampowered.com/ISteamUserStats/GetSchemaForGame/v0002/?appid=${appId}&key=${apiKey}&format=json`)
  .then(response => response.json())
  .then(data => console.log('Game Schema:', data));
Response Structure
Common Parameters
All responses are typically returned in JSON format and contain various data structures depending on the endpoint. Below are common elements you might encounter:

response: The main container for the response data.
playerstats: Contains user-specific statistics and achievements.
game: Contains game-specific data, such as achievement schemas.
GetOwnedGames Response
game_count: The number of games owned by the user.
games: An array of game objects, each containing:
appid: The application's unique identifier.
name: The name of the game.
playtime_forever: Total playtime in minutes.
GetUserStatsForGame Response
steamID: The user's Steam ID.
gameName: The name of the game.
achievements: An array of achievement objects, each containing:
apiname: The internal name of the achievement.
achieved: 1 if achieved, 0 otherwise.
unlocktime: UNIX timestamp of when the achievement was unlocked.
GetSchemaForGame Response
gameName: The name of the game.
availableGameStats: Contains game statistics, including:
achievements: An array of achievement schema objects, each containing:
name: The internal name of the achievement.
displayName: The display name of the achievement.
description: A description of the achievement.
icon: URL to the achievement's icon.
icongray: URL to the gray (locked) version of the achievement's icon.
Error Handling
Steam Web APIs may return errors for various reasons, such as invalid parameters or authentication issues. Common HTTP status codes and error messages include:

400 Bad Request: Missing or invalid parameters.
401 Unauthorized: Invalid or missing API key.
403 Forbidden: Access denied, possibly due to privacy settings.
500 Internal Server Error: Server-side issues.
Example Error Response:
json
{
  "error": "No match"
}
Handling Errors in JavaScript:
javascrip
fetch(apiUrl)
  .then(response => {
    if (!response.ok) {
      throw new Error(`Error: ${response.status} ${response.statusText}`);
    }
    return response.json();
  })
  .then(data => {
    // Process data
  })
  .catch(error => {
    console.error('API Error:', error);
  });
Additional Resources
Steam Web API Documentation
Steam API Key Registration
Steam Community Forums
Note: Always refer to the official Steam Web API Documentation for the most up-to-date information and additional details on using Steam's APIs.