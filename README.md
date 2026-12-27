![Icon](images/icon.png)

# RF Converter

The `RF Converter` is a custom component for Home Assistant that enables direct communication with the **RF Converter V3.0** to control devices using RF signals.

[Product Homepage](https://www.yetremotecontrol.com/products-detail-165885)

-----

## Installation

**Prerequisite**: Download the `Safemate` app (the vendor's official app) on a mobile device and sign up. Add a remote controller and keys as instructed by the vendor.

### 1\. Installation via the Marketplace (Recommended)

RF Converter is in the default catalog, so there is no need to add a custom repository.

**Home Assistant 2026.11 or newer** (HACS is built in as the [Marketplace](https://www.home-assistant.io/integrations/marketplace/)):

[![Open RF Converter in the Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=3735943886&repository=rf_converter&category=integration)

1.  **Open the Repository**: Select the button above, or go to **Settings** \> **Marketplace** and search for "**RF Converter**".
2.  **Install the Integration**: Select **Install**, review the version shown, and select **Install** again.
3.  **Restart if Asked**: If Home Assistant reports that a restart is needed, restart it to complete the installation.

**Home Assistant 2026.10 or older** (with [HACS](https://hacs.xyz/) installed):

1.  **Download the Integration**: Open **HACS**, search for "**RF Converter**", open it, and click the **Download** button.
2.  **Restart Home Assistant**: Restart the Home Assistant instance to complete the installation.

### 2\. Manual Installation

1.  **Download**: Clone the Git master branch or download it as a ZIP file.
2.  **Copy Files**: Copy the `rf_converter` directory to Home Assistant's `custom_components` directory.
3.  **Restart Home Assistant**: Restart the Home Assistant instance to complete the installation.

-----

## Component Configuration

1.  Add the `RF Converter` integration in Home Assistant.
2.  When prompted, enter the username found in the `Safemate` app.

-----

## Security and Data Transmission

Please read this section before installing.

- **Plaintext HTTP**: When remote controller data is loaded (on first setup and when the `reload_remote` action is called), the integration sends your Safemate account name and a fixed request code to the vendor's server at `http://47.254.152.213/`. This request uses plain HTTP, so the data is **not encrypted** and can be read by anyone on the network path.
- **Vendor app behavior**: The official Safemate app also transmits data in plaintext, as observed by the maintainer. This integration follows the same communication method as the vendor app.
- **Fixed request code**: The request code used in this integration is the same value that the official Safemate app sends with its requests. It is shared across all installations, is not a per-user credential, and is not an official API key. It is not a hidden value.
- **Vendor server dependency**: Remote controller data is retrieved from the vendor's cloud server. If the server is unavailable, the initial setup and the `reload_remote` action will fail. Once the data has been saved locally (in Home Assistant's `.storage` directory), commands are sent directly to the RF Converter over the local network (UDP port 26258) and do not require the vendor server.

Use this integration at your own discretion, on a network you trust.

-----

## Usage

Once installed, the following actions will be available. No devices or entities are created by this integration.

  - **RF Converter: reload\_remote**: This action obtains remote controller data from the vendor's cloud server and saves it locally. It's automatically called during the first run. Use this manually to update local data if any changes are made to remotes in the `Safemate` app.

  - **RF Converter: send\_command**: This action sends an RF signal from the RF Converter V3.0 to a target device. The `remote` and `key` parameters must be provided, which must exactly match the names used in the `Safemate` app.

> **Note**: The RF Converter's IP address is taken from the saved remote controller data. If the converter's IP address changes (e.g. a new DHCP lease), call `reload_remote` to update it.

### Example YAML

To call the `Power On` key of a remote named `My Remote`, use the following YAML code:

```yaml
action: rf_converter.send_command
data:
  remote: My Remote
  key: Power On
```

![Usage](images/usage.png)
