# SIM GSM Add-on for Home Assistant

Home Assistant Add-on za upravljanje GSM modemom putem serijskog porta.

Aplikacija je napisana u **C# / ASP.NET Core / .NET 8** i omogućuje:

- slanje AT naredbi
- telefonske pozive
- prekid poziva
- slanje SMS poruka
- korištenje REST API-ja iz Home Assistanta
- automatski reconnect serijskog porta

## Arhitektura

```text
Home Assistant
    ↓
SIM GSM Add-on
    ↓
ASP.NET Core API
    ↓
Serial port
    ↓
GSM modem
    ↓
Poziv / SMS
