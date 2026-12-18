<p align="right"><a href="#pt">Português</a> · <a href="#en">English</a></p>

<a id="pt"></a>

# Política de Privacidade — HECTMAP

**Última atualização:** 17 de dezembro de 2026  
**Desenvolvedor:** Carlos Eduardo de Lima Carvalho (Almac Geo)  
**Contato:** [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com)

Esta política explica quais dados o aplicativo HECTMAP para Android ("App") usa, para quê, com quem eles são compartilhados e como você pode pedir a exclusão deles. Ela vale a partir da versão 2.0 do App.

## 1. Resumo

- Você pode usar o App **sem conta** (modo offline). Nesse caso, nenhum dado pessoal seu é enviado para nós, a não ser que você mande um feedback (item 2e).
- Se você **entrar com a sua Conta Google**, o Firebase (do Google) guarda o seu nome, e-mail, foto de perfil e um identificador da conta, apenas para manter o seu login.
- Os **polígonos** que você desenha e os **caminhos** que você grava ficam **somente no seu aparelho**.
- Se você **enviar um feedback**, a nota, o seu comentário e algumas informações técnicas do aparelho vão para o Firebase (do Google), para melhorarmos o App.
- O App **não exibe anúncios**, não usa o ID de publicidade e **não vende** os seus dados.

## 2. Dados que o App usa

### a) Conta Google (opcional)

O login é feito pelo Google Sign-In e pelo Firebase Authentication, serviços do Google. Quando você entra, o Firebase recebe e guarda:

- nome;
- endereço de e-mail;
- link da foto de perfil;
- identificador único da conta (UID).

O nome, o e-mail e a foto também ficam salvos no seu aparelho para mostrar quem está conectado. Nós nunca recebemos a sua senha do Google.

### b) Localização e gravação de caminhos

Com a sua permissão, o App usa a localização do aparelho (aproximada e exata) para mostrar onde você está no mapa, centralizar a visualização, gravar caminhos e guiar você quando segue um caminho.

**Gravação de caminhos:** quando você toca em "Gravar caminho", o App continua recebendo a localização mesmo com a tela desligada ou com o App em segundo plano, para que o caminho não fique com falhas. Enquanto isso, o Android mostra uma notificação fixa de que o caminho está sendo gravado. A gravação só começa quando você pede e termina quando você toca em Parar.

Os caminhos gravados (posições, horários, velocidade, altitude e direção) ficam salvos **apenas no seu aparelho**. Nós não recebemos nem guardamos o seu histórico de localização. Você pode negar ou retirar a permissão de localização a qualquer momento nas configurações do Android; o App continua funcionando, só sem mostrar a sua posição e sem gravar caminhos.

### c) Polígonos, caminhos, arquivos e preferências

Os polígonos que você desenha, os caminhos que você grava, os arquivos que você importa e as suas preferências (tema, idioma, unidade de área, tipo de mapa) ficam salvos **apenas no armazenamento do App no seu aparelho**. Eles não são enviados para nenhum servidor nosso.

- **Exportar e compartilhar:** o App cria um arquivo KML, GeoJSON ou GPX numa pasta do próprio App ou abre o menu de compartilhamento do Android, e é você quem escolhe para onde enviar. Quem receber o arquivo poderá ver o polígono ou o caminho.
- **Importar:** o App lê apenas o arquivo KML, GeoJSON ou GPX que você escolher, abrir ou compartilhar com ele.

O App não acessa as suas fotos, contatos ou outros arquivos.

### d) Mapa (Mapbox)

As imagens do mapa (satélite e ruas) são carregadas dos servidores da Mapbox. Para isso, a Mapbox recebe dados técnicos, como endereço IP, modelo do aparelho, versão do sistema e as regiões do mapa que estão sendo carregadas. O componente de mapa da Mapbox também pode enviar dados de uso e diagnóstico, que podem incluir localização, de forma anônima, para melhorar o serviço dela.

### e) Feedback (opcional)

De vez em quando o App pergunta o que você está achando dele, e você também pode mandar um feedback pelas Configurações. Enviar é opcional. Se você enviar, o App manda para o Cloud Firestore (banco de dados do Firebase, do Google):

- a nota (1 a 5 estrelas), o tipo (sugestão, problema, elogio ou outro) e o texto que você escreveu;
- o idioma e a versão do App, a versão do Android e o modelo do aparelho;
- quantos polígonos e caminhos você tem (só a quantidade, não o conteúdo) e em que momento o pedido de feedback apareceu;
- um código aleatório criado pelo App, que não identifica você e serve só para agrupar os feedbacks do mesmo aparelho;
- o identificador da sua conta (UID), se você estiver conectado com a Conta Google.

Sem internet, o feedback fica guardado no aparelho e é enviado depois. Por favor, não escreva dados pessoais no texto do feedback.

### f) Avisos de atualização

Ao abrir, o App pergunta à Google Play se existe uma versão nova, para avisar você. A atualização é baixada e instalada pela própria Google Play.

## 3. Como usamos os dados

- Manter o seu login e mostrar qual conta está conectada.
- Oferecer as funções do App: mapa, desenho e medição de áreas, gravação e acompanhamento de caminhos, importação e exportação.
- Entender problemas e melhorar o App a partir dos feedbacks.
- Avisar quando existir uma versão nova do App.
- Responder quando você entrar em contato conosco.

Não usamos os seus dados para publicidade e não criamos perfis sobre você.

## 4. Compartilhamento

Não vendemos nem alugamos os seus dados. Eles só passam por estes prestadores de serviço, que têm as próprias políticas:

- **Google** (Google Sign-In, Firebase Authentication, Cloud Firestore para os feedbacks e Google Play para os avisos de atualização): [policies.google.com/privacy](https://policies.google.com/privacy)
- **Mapbox** (mapas): [mapbox.com/legal/privacy](https://www.mapbox.com/legal/privacy)

Os servidores desses prestadores podem ficar fora do Brasil, por exemplo nos Estados Unidos. Também podemos divulgar dados se a lei ou uma ordem judicial exigir.

## 5. Armazenamento e segurança

Os dados enviados pela internet trafegam por conexão criptografada (HTTPS). Os dados da conta ficam no Firebase enquanto a sua conta existir. Os feedbacks ficam no Firestore enquanto forem úteis para melhorar o App; só nós temos acesso a eles, e o App não consegue ler os feedbacks enviados. Os dados no aparelho ficam lá até você sair da conta (dados de login), apagar o item no App, limpar os dados do App ou desinstalá-lo. Nenhum método de transmissão ou armazenamento é 100% seguro, mas usamos os recursos de segurança dos serviços acima para proteger os seus dados.

## 6. Seus direitos e a exclusão dos dados

Pela Lei Geral de Proteção de Dados (Lei nº 13.709/2018), você pode pedir para confirmar se tratamos os seus dados, acessá-los, corrigi-los ou excluí-los, e pode retirar o seu consentimento a qualquer momento.

- **Sair da conta** (Configurações → Conta → Sair da conta) apaga do aparelho os dados de login. Os seus polígonos e caminhos continuam no aparelho.
- **Desinstalar o App** ou limpar os dados dele apaga tudo o que ele guardou no aparelho, inclusive polígonos, caminhos e arquivos importados.
- **Excluir a conta:** envie um e-mail para [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com), a partir do endereço da sua conta, pedindo a exclusão. Apagamos os seus dados do Firebase, inclusive os feedbacks ligados à sua conta, em até 30 dias e confirmamos por e-mail.
- **Excluir um feedback enviado sem conta:** envie um e-mail com a data e o texto aproximados do feedback, e nós o apagamos.

O passo a passo completo está na página de [Exclusão de Conta e Dados](https://carlaogeo.github.io/HECTMAP/exclusao.html).

## 7. Crianças

O App não é direcionado a crianças. Se você souber que uma criança nos forneceu dados pessoais, fale conosco que nós os apagaremos.

## 8. Anúncios

Atualmente o App não exibe anúncios nem usa o ID de publicidade do aparelho. Se isso mudar, esta política será atualizada antes.

## 9. Alterações nesta política

Quando esta política mudar, a nova versão será publicada nesta página com a data de atualização.

## 10. Contato

Dúvidas ou pedidos sobre os seus dados: [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com)

Veja também os [Termos de Uso](https://carlaogeo.github.io/HECTMAP/termos.html).

---

<a id="en"></a>

# Privacy Policy — HECTMAP

**Last updated:** December 17, 2026  
**Developer:** Carlos Eduardo de Lima Carvalho (Almac Geo)  
**Contact:** [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com)

*This is a translation of the Portuguese version above. If the two differ, the Portuguese version prevails, except where the law of your country requires otherwise.*

This policy explains which data the HECTMAP Android app (the "App") uses, why, who it is shared with and how you can ask for it to be deleted. It applies from version 2.0 of the App onward.

## 1. Summary

- You can use the App **without an account** (offline mode). In that case, no personal data of yours is sent to us, unless you send feedback (section 2e).
- If you **sign in with your Google Account**, Firebase (by Google) stores your name, email, profile photo and an account identifier, only to keep you signed in.
- The **polygons** you draw and the **paths** you record stay **only on your device**.
- If you **send feedback**, your rating, your comment and some technical information about the device go to Firebase (by Google), so we can improve the App.
- The App **shows no ads**, does not use the advertising ID and **does not sell** your data.

## 2. Data the App uses

### a) Google Account (optional)

Sign-in is handled by Google Sign-In and Firebase Authentication, both Google services. When you sign in, Firebase receives and stores:

- name;
- email address;
- profile photo link;
- unique account identifier (UID).

Your name, email and photo are also saved on your device to show who is signed in. We never receive your Google password.

### b) Location and path recording

With your permission, the App uses the device location (approximate and precise) to show where you are on the map, center the view, record paths and guide you when you follow a path.

**Path recording:** when you tap "Record path", the App keeps receiving the location even with the screen off or with the App in the background, so the path has no gaps. Meanwhile, Android shows an ongoing notification that the path is being recorded. Recording only starts when you ask for it and ends when you tap Stop.

Recorded paths (positions, times, speed, altitude and direction) are saved **only on your device**. We do not receive or keep your location history. You can deny or revoke the location permission at any time in the Android settings; the App keeps working, just without showing your position and without recording paths.

### c) Polygons, paths, files and preferences

The polygons you draw, the paths you record, the files you import and your preferences (theme, language, area unit, map type) are saved **only in the App's storage on your device**. They are not sent to any server of ours.

- **Export and share:** the App creates a KML, GeoJSON or GPX file in a folder of its own or opens the Android share menu, and you choose where to send it. Whoever receives the file will be able to see the polygon or the path.
- **Import:** the App reads only the KML, GeoJSON or GPX file you choose, open or share with it.

The App does not access your photos, contacts or other files.

### d) Map (Mapbox)

Map imagery (satellite and streets) is loaded from Mapbox servers. To do that, Mapbox receives technical data such as IP address, device model, system version and the map areas being loaded. The Mapbox map component may also send usage and diagnostic data, which may include location, anonymously, to improve its service.

### e) Feedback (optional)

From time to time the App asks what you think of it, and you can also send feedback from Settings. Sending it is optional. If you send it, the App sends to Cloud Firestore (Firebase's database, by Google):

- the rating (1 to 5 stars), the type (suggestion, problem, praise or other) and the text you wrote;
- the App's language and version, the Android version and the device model;
- how many polygons and paths you have (only the number, not their content) and when the feedback request appeared;
- a random code created by the App, which does not identify you and only groups feedback from the same device;
- your account identifier (UID), if you are signed in with your Google Account.

Without internet, the feedback is kept on the device and sent later. Please do not write personal data in the feedback text.

### f) Update notices

When it opens, the App asks Google Play whether there is a new version, so it can let you know. The update is downloaded and installed by Google Play itself.

## 3. How we use data

- To keep you signed in and show which account is signed in.
- To provide the App's features: map, drawing and measuring areas, recording and following paths, import and export.
- To understand problems and improve the App based on feedback.
- To let you know when a new version of the App is available.
- To reply when you contact us.

We do not use your data for advertising and we do not build profiles about you.

## 4. Sharing

We do not sell or rent your data. It only goes through these service providers, which have their own policies:

- **Google** (Google Sign-In, Firebase Authentication, Cloud Firestore for feedback and Google Play for update notices): [policies.google.com/privacy](https://policies.google.com/privacy)
- **Mapbox** (maps): [mapbox.com/legal/privacy](https://www.mapbox.com/legal/privacy)

These providers' servers may be outside Brazil, for example in the United States. We may also disclose data if required by law or a court order.

## 5. Storage and security

Data sent over the internet travels over an encrypted connection (HTTPS). Account data stays in Firebase while your account exists. Feedback stays in Firestore while it is useful to improve the App; only we have access to it, and the App cannot read the feedback that was sent. Data on the device stays there until you sign out (sign-in data), delete the item in the App, clear the App's data or uninstall it. No method of transmission or storage is 100% secure, but we rely on the security features of the services above to protect your data.

## 6. Your rights and data deletion

Under Brazil's General Data Protection Law (Law No. 13,709/2018), you can ask us to confirm whether we process your data, to access, correct or delete it, and you can withdraw your consent at any time.

- **Signing out** (Settings → Account → Sign out) deletes the sign-in data from the device. Your polygons and paths stay on the device.
- **Uninstalling the App** or clearing its data deletes everything it stored on the device, including polygons, paths and imported files.
- **Deleting your account:** email [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com) from your account's address asking for deletion. We delete your data from Firebase, including feedback linked to your account, within 30 days and confirm by email.
- **Deleting feedback sent without an account:** email us the approximate date and text of the feedback, and we will delete it.

The full steps are on the [Account and Data Deletion](https://carlaogeo.github.io/HECTMAP/exclusao.html) page.

## 7. Children

The App is not directed at children. If you learn that a child has given us personal data, contact us and we will delete it.

## 8. Ads

The App currently shows no ads and does not use the device's advertising ID. If that changes, this policy will be updated first.

## 9. Changes to this policy

When this policy changes, the new version will be published on this page with its update date.

## 10. Contact

Questions or requests about your data: [carlosedulc17077@gmail.com](mailto:carlosedulc17077@gmail.com)

See also the [Terms of Use](https://carlaogeo.github.io/HECTMAP/termos.html).
