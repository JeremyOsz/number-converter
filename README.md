# Phone Number Area Code Converter

I got annoyed at trying to remember how to convert old phone numbers from Australia to use on whatsapp and it was easier to save my own app to do this rather than google it - so here you go, feel free to use for your own needs!

## Features

- 🌍 **Multi-Country Support**: Supports 20 countries including:
  - United States, United Kingdom, Australia
  - Major European countries (Germany, France, Italy, Spain, Netherlands, Belgium, Switzerland, Austria)
  - Nordic countries (Sweden, Norway, Denmark, Finland)
  - Additional countries (Ireland, Portugal, Poland, Czech Republic, Greece)

- ✅ **Automatic Leading Zero Removal**: Intelligently removes the domestic "0" prefix when converting to international format
  - Enter `02012345678` (UK) → Converts to `+44 20 1234 5678`
  - Enter `03012345678` (Germany) → Converts to `+49 30 1234 5678`

- 📋 **Copy to Clipboard**: One-click copy buttons for both the plain international number and formatted version

- 🎨 **Modern UI**: Beautiful, responsive design built with Tailwind CSS

- 📱 **Mobile-Friendly**: Works seamlessly on desktop and mobile devices

## How to Use

1. **Select a Country**: Choose the country for the phone number
2. **Enter Phone Number**: Type the local number (with or without the leading 0)
3. **Click Convert**: Get the international format instantly
4. **Copy**: Use the copy buttons to save the converted number

### Examples

**United Kingdom**:
- Input: `02012345678`
- Output: `+44 20 1234 5678`

**Germany**:
- Input: `03012345678`
- Output: `+49 30 1234 5678`

**United States**:
- Input: `5551234567`
- Output: `+1 555 123 4567`

**France**:
- Input: `0612345678`
- Output: `+33 6 12 34 56 78`

## Why Remove the Leading Zero?

In many countries (especially in Europe), phone numbers have a leading "0" for domestic dialing:
- Domestic format: `020 1234 5678` (UK)
- International format: `+44 20 1234 5678` (without the 0)

When adding numbers to WhatsApp or other international services, the leading 0 should NOT be included. This converter automatically handles this for you, ensuring your numbers work correctly with international services.

## Installation

No installation required! This is a static HTML file that works in any modern web browser.

Simply:
1. Open `index.html` in your web browser
2. Start converting!

## Technical Details

- **Pure HTML/CSS/JavaScript**: No build process, no dependencies
- **Tailwind CSS**: Via CDN for styling
- **Client-Side Only**: All processing happens in your browser - no data leaves your device
- **Privacy-First**: No tracking, no analytics, no external requests (except Tailwind CDN)

## Supported Countries

| Country | International Code | Example Input | Example Output |
|---------|-------------------|---------------|----------------|
| United States | +1 | 5551234567 | +1 5551234567 |
| United Kingdom | +44 | 02012345678 | +44 20 1234 5678 |
| Australia | +61 | 0212345678 | +61 2 1234 5678 |
| Germany | +49 | 03012345678 | +49 30 1234 5678 |
| France | +33 | 0612345678 | +33 6 12 34 56 78 |
| Italy | +39 | 0612345678 | +39 0612345678 |
| Spain | +34 | 091234567 | +34 912 345 67 |
| Netherlands | +31 | 0612345678 | +31 6 12345678 |
| Belgium | +32 | 021234567 | +32 21 23 45 67 |
| Switzerland | +41 | 021234567 | +41 21 23 45 67 |
| Austria | +43 | 01234567 | +43 1 234 56 7 |
| Sweden | +46 | 081234567 | +46 8 123 45 67 |
| Norway | +47 | 21234567 | +47 21 23 45 67 |
| Denmark | +45 | 20123456 | +45 20 12 34 56 |
| Finland | +358 | 0123456789 | +358 0123456789 |
| Ireland | +353 | 081234567 | +353 8 123 4567 |
| Portugal | +351 | 091234567 | +351 912 345 67 |
| Poland | +48 | 601234567 | +48 601234567 |
| Czech Republic | +420 | 601234567 | +420 601234567 |
| Greece | +30 | 2101234567 | +30 21 01 23 4567 |

## License

Free to use for any purpose.

## Contributing

Contributions are welcome! If you'd like to add support for additional countries or improve the formatting, feel free to submit a pull request.

