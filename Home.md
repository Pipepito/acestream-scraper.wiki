# Acestream Scraper

## Guidelines to contribute data to improve the scraper can be found [here](https://github.com/Pipepito/acestream-scraper/wiki/8.-Contributing-Data-to-Improve-Scrapers)


## Project Overview

Acestream Scraper is a Python-based web application that automatically retrieves Acestream channel information from various sources and generates M3U playlists that can be used with any media player supporting the Acestream protocol.

Built using Flask, BeautifulSoup, and SQLAlchemy, this application provides a comprehensive solution for managing and accessing Acestream channels through an intuitive web interface.

[![Release Pipeline](https://github.com/Pipepito/acestream-scraper/actions/workflows/release.yml/badge.svg)](https://github.com/Pipepito/acestream-scraper/actions/workflows/release.yml)

## Key Features

- **Automated Channel Discovery**: Scrapes Acestream channel information from multiple URLs
- **Multiple Format Support**: Extracts data from both JSON and HTML content
- **M3U Playlist Generation**: Creates playlists compatible with popular media players
- **On-Demand Updates**: Refreshes channel data when needed
- **Web Interface**: User-friendly dashboard for managing channels and configuration
- **ZeroNet Support**: Can scrape content from ZeroNet sites
- **Database Management**: Complete with migration support
- **Built-in Acestream Integration**: Optional integrated Acestream engine with Acexy proxy
- **External Acestream Support**: Connect to existing Acestream Engine instances
- **Channel Status Monitoring**: Check which channels are online or offline
- **Interactive Setup**: Easy configuration through a setup wizard
- **Search Functionality**: Find specific channels quickly
- **Automatic Rescanning**: Configure intervals for automatic updates
- **API Documentation**: OpenAPI/Swagger UI for developers
- **Health Monitoring**: Comprehensive system health checks

## Architecture

The application follows a service-oriented architecture with:

- Repository pattern for data access
- Service layer for business logic
- Migrations support for database changes
- Async task management
- Clear separation of concerns
- Integration with external services (Acestream, Acexy, ZeroNet)

## Wiki Navigation

- [Requirements](https://github.com/Pipepito/acestream-scraper/wiki/2.-Requirements) - System and software requirements
- [Docker Guide](https://github.com/Pipepito/acestream-scraper/wiki/2.1-Docker) - Learn about Docker and how it works with this app
- [Installation Guide](https://github.com/Pipepito/acestream-scraper/wiki/3.-Installation) - How to install and set up the application
- [Configuration Reference](https://github.com/Pipepito/acestream-scraper/wiki/4.-Configuration) - Detailed configuration information
- [Usage Guide](https://github.com/Pipepito/acestream-scraper/wiki/5.-Usage) - How to use the application's features
- [FAQ](https://github.com/Pipepito/acestream-scraper/wiki/6.-FAQ) - Frequently asked questions



## License

This project is licensed under the MIT License.

## Acknowledgements

Special thanks to the developers of Flask, BeautifulSoup, SQLAlchemy, and other dependencies used in this project.

- [Acexy](https://github.com/Javinator9889/acexy) - Enhanced Acestream proxy interface
- [Acestream-http-proxy](https://github.com/martinbjeldbak/acestream-http-proxy) - HTTP proxy for Acestream
