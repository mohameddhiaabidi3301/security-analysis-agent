# Automated Security Analysis Agent

A personal project (2024) implementing an agentic system built with **LangChain** that automates security analysis by combining **Shodan** and **VirusTotal** data.

## Overview

This project streamlines repetitive security triage by orchestrating automated lookups across external threat intelligence sources and consolidating the results into a unified analysis, reducing manual analysis time by **40%**.

## Features

- **Automated threat enrichment** combining findings from multiple intelligence sources
- **API integrations** with Shodan and VirusTotal
- **40% reduction** in manual security analysis time

## Tech Stack

- **Python**
- **LangChain**
- **Shodan API**
- **VirusTotal API**

## How It Works

At a high level, the LangChain-based agent accepts a security analysis target, queries both the Shodan and VirusTotal APIs, and consolidates the returned findings to support faster threat assessment.

## Configuration

Users must provide their own Shodan and VirusTotal API keys via environment variables. API keys must never be committed to the repository.

## Status

The full source code is not published yet.

## Author

**Mohamed Dhia Al Islem Abidi**

- LinkedIn: [https://www.linkedin.com/in/mohamed-dhia-abidi/](https://www.linkedin.com/in/mohamed-dhia-abidi/)
- GitHub: [https://github.com/mohameddhiaabidi3301](https://github.com/mohameddhiaabidi3301)
