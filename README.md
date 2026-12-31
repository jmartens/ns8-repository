# jmartens NS8 Software Repository

NethServer 8 software repository hosted at **https://nethserver.snetram.nl**.

## Usage

In the NS8 Cluster Admin UI, go to **Settings → Software repositories → Add repository** and enter:

    https://nethserver.snetram.nl

Or add it via CLI on the leader node:

    api-cli run add-repository --data '{"name":"jmartens","url":"https://nethserver.snetram.nl","status":true}'
