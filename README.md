# escrow signer check for ID reader .NET

Verifies signers before releasing escrow documents. Written in C#, targeting ID reader .NET.

A live selfie during the session is matched to the ID uploaded earlier, then docs unlock.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Lift whatever's useful here into your own project.
