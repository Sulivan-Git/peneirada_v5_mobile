# 📱 Como Rodar o Peneirada no Expo Go

Esta é a **Opção 2** para a sua apresentação. Ela permite que você abra o site dentro de um aplicativo "casca" usando o Expo.

## 1. No seu Celular
1.  Instale o aplicativo **Expo Go** (disponível na Play Store e App Store).

## 2. No seu Notebook
1.  Certifique-se de que você tem o **Node.js** instalado.
2.  Abra o terminal na pasta `peneirada-mobile-expo`.
3.  Instale as dependências (apenas na primeira vez):
    ```bash
    npm install
    ```
4.  Inicie o servidor do Expo:
    ```bash
    npx expo start
    ```
5.  Um **QR Code** aparecerá no seu terminal.

## 3. Conectando
1.  Abra o app **Expo Go** no seu celular.
2.  Escaneie o QR Code que apareceu no notebook.
3.  **Importante:** O celular e o notebook precisam estar no **mesmo Wi-Fi**.

---

### ⚠️ Dica de Ouro
No arquivo `App.js`, eu já coloquei o seu IP: `192.168.30.106`. Se o seu IP mudar no dia da apresentação, você precisará abrir o `App.js` e atualizar o número lá para que o app consiga encontrar o site.

**Qual a diferença para o PWA?**
No Expo Go, você mostra que sabe trabalhar com **React Native**, o que é muito valorizado. O resultado visual será idêntico ao PWA, mas rodando dentro do ambiente do Expo.
