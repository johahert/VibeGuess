# Use the official .NET SDK image to build the application
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy the solution file and project files first to leverage Docker cache
COPY src/VibeGuess.sln ./
COPY src/VibeGuess.Api/VibeGuess.Api.csproj VibeGuess.Api/
COPY src/VibeGuess.Core/VibeGuess.Core.csproj VibeGuess.Core/
COPY src/VibeGuess.Infrastructure/VibeGuess.Infrastructure.csproj VibeGuess.Infrastructure/
COPY src/VibeGuess.Quiz.Generation/VibeGuess.Quiz.Generation.csproj VibeGuess.Quiz.Generation/
COPY src/VibeGuess.Spotify.Authentication/VibeGuess.Spotify.Authentication.csproj VibeGuess.Spotify.Authentication/
COPY src/VibeGuess.Spotify.Playback/VibeGuess.Spotify.Playback.csproj VibeGuess.Spotify.Playback/
COPY tests/VibeGuess.Api.Tests/VibeGuess.Api.Tests.csproj ../tests/VibeGuess.Api.Tests/
COPY tests/VibeGuess.Infrastructure.Tests/VibeGuess.Infrastructure.Tests.csproj ../tests/VibeGuess.Infrastructure.Tests/
COPY tests/VibeGuess.Integration.Tests/VibeGuess.Integration.Tests.csproj ../tests/VibeGuess.Integration.Tests/
COPY tests/VibeGuess.Quiz.Tests/VibeGuess.Quiz.Tests.csproj ../tests/VibeGuess.Quiz.Tests/
COPY tests/VibeGuess.Spotify.Tests/VibeGuess.Spotify.Tests.csproj ../tests/VibeGuess.Spotify.Tests/

# Restore dependencies
RUN dotnet restore

# Copy the rest of the source code
COPY src/ .
COPY tests/ ../tests/

# Build and publish the API project
WORKDIR /src/VibeGuess.Api
RUN dotnet publish -c Release -o /app/publish

# Use the official ASP.NET Core runtime image for the final stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

# Expose port 8080 (default for .NET 8 container)
EXPOSE 8080

# Set the entry point
ENTRYPOINT ["dotnet", "VibeGuess.Api.dll"]
