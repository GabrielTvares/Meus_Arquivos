
# Instalação do Postman via Arquivo `.tar.gz` no Ubuntu

## Link p/ Download: https://www.postman.com/downloads/

## Comando completo
```terminal bash
tar -xvzf postman-linux-x64.tar.gz && \
sudo mv Postman /opt/ && \
echo "[Desktop Entry]
Name=Postman
Exec=/opt/Postman/Postman
Icon=/opt/Postman/app/resources/app/assets/icon.png
Type=Application
Categories=Development;" | sudo tee /usr/share/applications/postman.desktop > /dev/null && \
sudo chmod +x /usr/share/applications/postman.desktop && \
sudo ln -sf /opt/Postman/Postman /usr/local/bin/postman && \
sudo update-desktop-database
```

## Explicação passo a passo

###  Extrair o arquivo
```bash
tar -xvzf postman-linux-x64.tar.gz
```
Extrai o arquivo compactado e cria a pasta `Postman`.

###  Mover para `/opt`
```bash
sudo mv Postman /opt/
```
Move a pasta para o diretório de programas manuais.

###  Criar o atalho no sistema
```bash
echo "[Desktop Entry]
Name=Postman
Exec=/opt/Postman/Postman
Icon=/opt/Postman/app/resources/app/assets/icon.png
Type=Application
Categories=Development;" | sudo tee /usr/share/applications/postman.desktop > /dev/null
```
Cria o arquivo `.desktop` para aparecer no menu.

###  Dar permissão de execução
```bash
sudo chmod +x /usr/share/applications/postman.desktop
```
Torna o atalho executável.

###  Criar atalho no terminal
```bash
sudo ln -sf /opt/Postman/Postman /usr/local/bin/postman
```
Permite abrir o Postman digitando `postman` no terminal.

###  Atualizar base de atalhos
```bash
sudo update-desktop-database
```
Atualiza o cache de atalhos do sistema.

---

## Uso
- Pelo menu: buscar por "Postman"
- Pelo terminal:
```bash
postman
```

## Remoção
```bash
sudo rm -rf /opt/Postman
sudo rm /usr/local/bin/postman
sudo rm /usr/share/applications/postman.desktop
sudo update-desktop-database
```
