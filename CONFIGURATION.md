# Backend configuration

This repository contains the original ASP.NET Core 8 API. The [frontend setup](https://github.com/thuminhnt/my-app/blob/main/CONFIGURATION.md) is documented separately. The hosted demo has deployment-specific changes, including the Groq fallback.

## Run locally

Install the .NET 8 SDK and PostgreSQL. From the repository root:

```bash
dotnet restore
dotnet dev-certs https --trust
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-postgresql-connection-string>"
dotnet ef database update
dotnet run
```

The original frontend targets `https://localhost:7082`. Check the selected launch profile in `Properties/launchSettings.json` if the port differs. The Swagger UI is available at the API root in development.

## Integration settings

Use ASP.NET Core User Secrets locally and environment variables on the hosting service. In environment variable names, replace each colon with two underscores.

| Integration | Settings |
| --- | --- |
| VNPay | `VNPay:TmnCode`, `VNPay:HashSecret`, `VNPay:PaymentUrl`, `VNPay:ReturnUrl`, `VNPay:IpnUrl` |
| MoMo | `MoMo:PartnerCode`, `MoMo:AccessKey`, `MoMo:SecretKey`, `MoMo:ApiEndpoint`, `MoMo:RedirectUrl`, `MoMo:IpnUrl` |
| VietQR | `VietQR:BankId`, `VietQR:AccountNo`, `VietQR:AccountName` |
| Gemini | `GeminiAI:Enabled`, `GeminiAI:ApiKey`, optional `GeminiAI:ChatApiKey` |

For local gateway testing, use a public HTTPS tunnel to the API, for example `ngrok http https://localhost:7082`. Register the VNPay IPN endpoint `/api/Wallet/vnpay/ipn` with the sandbox merchant and configure the MoMo IPN endpoint `/api/Wallet/momo/ipn`. Both browser return URLs should point to the frontend route `/payment/callback`.

Keep merchant credentials, AI keys, and account passwords in the secret store. The public README lists only VNPay's sandbox card.
