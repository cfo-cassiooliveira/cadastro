# API do cadastro (BFF). Contexto de build: raiz do repositório (Directory.*.props compartilhados).
# Imagens fixadas por tag e digest (OWASP A03): a base só muda por commit. Atualize os dois juntos.
FROM mcr.microsoft.com/dotnet/sdk:10.0.405@sha256:75e4e163eab3277548a21815b44d3ac4aef3ecfd86150ab7543ba9074555dc2e AS build
WORKDIR /src
COPY Directory.Build.props Directory.Packages.props .editorconfig ./
COPY cadastro-backend/src/ cadastro-backend/src/
RUN dotnet publish cadastro-backend/src/Cadastro.Api -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0.16@sha256:48d998547a4ababd526e52f9d11420393ca8671648025978813ec7f46feae8b4
WORKDIR /app
COPY --from=build /app .
# Diretório das chaves do Data Protection (volume): do usuário da aplicação, que não é root.
RUN mkdir /keys && chown "$APP_UID" /keys
# Usuário não-root fornecido pela imagem oficial.
USER $APP_UID
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "Cadastro.Api.dll"]
