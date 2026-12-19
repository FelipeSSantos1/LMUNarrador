# Narrador LMU

🇧🇷 **Português** · 🇬🇧 [English](README.en.md)

Narração ao vivo de corridas do **Le Mans Ultimate (LMU)** com duas vozes: um **narrador**, que
descreve a ação, e um **comentarista**, que analisa a corrida. Feito para lives e gravações: o
áudio sai separado, e você o capta no OBS com o VB-Cable.

Aqui estão os downloads do app e o passo a passo para ativar a sua assinatura e configurar as
chaves de IA e do Fish Audio.

- Baixe a versão mais recente em **[Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest)**.
- Assinatura (mensal ou anual): **[comprar a licença](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)**.

> **Antes de comprar: o app precisa de duas chaves de API suas, além da assinatura.**
> Você cria cada uma no site do serviço, e o uso é cobrado **na sua conta**, à parte da
> assinatura:
>
> 1. **Uma chave de IA (LLM)**, que escreve as falas: **Gemini**, do Google, que tem plano
>    **gratuito** (seção 4), **ou DeepSeek**, pago com saldo pré-pago (seção 5).
> 2. **Uma chave do Fish Audio**, a voz do app. É **paga**: cerca de **US$ 1,21 por hora** de
>    corrida no padrão, menos se você narrar só parte dos eventos (seção 6).
>
> Sem a chave do Fish o app fica **mudo**. Sem a chave de IA as falas não são escritas pela
> IA: sobram só falas prontas, repetitivas.

---

## Sumário

- [Veja em ação](#veja-em-ação)
- [O que ele faz](#o-que-ele-faz)
- [Requisitos](#requisitos)
- [Assinatura](#assinatura)
- [1. Instalação](#1-instalação)
- [2. Ativar a sua assinatura](#2-ativar-a-sua-assinatura)
- [3. Chaves de API: o que são e onde colar](#3-chaves-de-api-o-que-são-e-onde-colar)
- [4. Criar a chave do Gemini](#4-criar-a-chave-do-gemini)
- [5. Criar a chave do DeepSeek](#5-criar-a-chave-do-deepseek)
- [6. A voz: Fish Audio](#6-a-voz-fish-audio)
- [7. Atualizar o app](#7-atualizar-o-app)
- [8. Problemas comuns](#8-problemas-comuns)
- [9. Privacidade](#9-privacidade)

---

## Veja em ação

- Canal com vários vídeos do app funcionando: **https://www.youtube.com/@LMUinVR**
- Vídeo de exemplo: [ver no YouTube](https://youtube.com/shorts/gEExHJTlZ5o)

| | |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/38d7f3b1-ac04-443a-9c38-07fa38eb75cf" width="420" alt="Aba Painel"><br>**Painel** | <img src="https://github.com/user-attachments/assets/ec4c0146-9482-446a-9247-10a6c6178bcf" width="420" alt="Aba Vozes"><br>**Vozes** |
| <img src="https://github.com/user-attachments/assets/cbdc1126-75b7-4c91-b159-9669ce7f2e64" width="420" alt="Aba Personalidade"><br>**Personalidade** | <img src="https://github.com/user-attachments/assets/fdf4aead-653d-4a9f-8bbc-6fd11a14773e" width="420" alt="Aba Chaves"><br>**Chaves** |
| <img src="https://github.com/user-attachments/assets/1eee11cf-0d56-4d88-8cf9-bd65e72a2259" width="420" alt="Aba LLM"><br>**LLM** | |

---

## O que ele faz

- **Lê o jogo direto.** Usa a telemetria em memória compartilhada do LMU. Não precisa instalar
  plugin: basta ligar *Enable Plugins* nas configurações do jogo.
- **Duas vozes que conversam entre si.** O narrador descreve a ação; o comentarista analisa a
  corrida. Cada evento gera de 1 a 3 falas curtas.
- **Sabe o que importa.** Foca na classe do seu carro (por exemplo GT3). Avisa quando carros de
  classes mais rápidas se aproximam por trás e também narra eventos graves de qualquer classe:
  acidente, líder rodando, bandeira amarela geral (FCY) e chuva.
- **Nunca trava o jogo.** A telemetria roda em threads próprias e nunca espera pela narração
  nem pelo áudio.
- **Pronto para live.** Manda a narração para um dispositivo de áudio separado (por exemplo o
  VB-Cable), que aparece como uma fonte própria no OBS. Também pode tocar no alto-falante.
- **Portátil.** Uma pasta, sem instalador e sem gravar nada fora dela. Para desinstalar, apague
  a pasta.
- **Voz natural, com emoção.** As vozes vêm do **Fish Audio**, pela internet: nada de síntese
  pesando no seu processador. Nos momentos fortes (acidente, ultrapassagem, chegada) a fala
  sai com emoção.
- **A IA não trava a narração.** Se o serviço de IA demorar ou falhar, o app usa falas prontas
  (templates).

---

## Requisitos

- Windows 11 (64 bits)
- Le Mans Ultimate com *Settings → Gameplay → Enable Plugins → ON* (feche e abra o jogo por
  completo depois de ligar)
- Internet durante a corrida (a voz vem do Fish Audio)
- Uma chave de API de IA (LLM), para escrever as falas: **Gemini** (tem plano gratuito, seção 4)
  **ou DeepSeek** (seção 5)
- Conta no **Fish Audio** com saldo e uma chave de API: é a voz do app (seção 6)
- Opcional: [VB-Cable](https://vb-audio.com/Cable/) para mandar a narração ao OBS como fonte
  separada

---

## Assinatura

A venda é feita pelo [Polar](https://polar.sh/), que cuida do pagamento e dos impostos. Depois
da compra, a chave de licença chega por e-mail e também fica em **Minhas compras**, o portal do
cliente do Polar (<https://polar.sh/lmu-narrador/portal>), onde você entra com o e-mail da compra.

| Plano | Preço | Inclui |
|-------|-------|--------|
| Mensal | CA$ 29,90 / mês | App completo: falas por IA e a voz do Fish Audio (você usa as suas próprias chaves de IA e do Fish) |
| Anual | CA$ 299,00 / ano | Igual ao mensal, com 2 meses grátis |

**[Comprar a licença](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)** (você escolhe o plano mensal ou o anual no checkout).

**Sem licença** o app abre, mas **fica mudo**: a voz do Fish Audio e as falas escritas por IA
exigem assinatura ativa.

- **Um computador ativo por chave.** Para usar em outro PC, abra o app no primeiro, vá na aba
  **Licença** e clique em **Desativar este computador**; depois ative a chave no outro. Se o
  primeiro PC não existe mais, libere a vaga em **Minhas compras**.
- A licença é conferida online a cada 6 horas e vale por até 7 dias sem internet.
- Se a assinatura terminar, o app fica mudo. Renove para a voz e as falas por IA voltarem.

---

## 1. Instalação

O app é **portátil**: uma pasta, sem instalador. Para desinstalar, apague a pasta.

1. Em [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest), baixe o arquivo `NarradorLMU-<versão>-win64.zip`.
2. **Extraia** o `.zip` para uma pasta sua, por exemplo `D:\Apps\NarradorLMU`. Use sempre a mesma pasta: as suas chaves, a licença e as configurações ficam dentro dela.
3. **Ative o plugin no LMU:** *Settings → Gameplay → Enable Plugins → ON*. Depois **feche e abra o jogo por completo**. Sem isso o app fica em "LMU: aguardando o jogo".
4. Abra o LMU e o `NarradorLMU.exe` com o **mesmo nível de permissão**: os dois normais (recomendado) ou os dois como administrador. Misturar faz a leitura falhar sem mensagem de erro.
5. Dê dois cliques em `NarradorLMU.exe`.

**Aviso do Windows:** o `.exe` não tem assinatura digital de empresa. O Windows Defender ou o SmartScreen pode mostrar um aviso na primeira vez ("O Windows protegeu o computador"). Se você baixou do link oficial acima, clique em **Mais informações → Executar assim mesmo**.

**Áudio:** a voz vem do Fish Audio, pela internet (seção 6); a pasta não traz nem baixa vozes. Para mandar a narração ao OBS como fonte separada, instale o [VB-Cable](https://vb-audio.com/Cable/) e escolha o dispositivo de saída na aba **Geral**.

---

## 2. Ativar a sua assinatura

**Sem licença o app abre, mas fica mudo.** Ele não usa a IA (Gemini ou DeepSeek) nem a voz do Fish Audio, e a janela principal mostra "Sem voz: ative a licença na aba Licença." Com a licença ativa, a IA e a voz ficam liberadas.

### Passo a passo

1. **Compre a assinatura** pelo link: **[comprar a licença](https://buy.polar.sh/polar_cl_RPAfyXGy7klokABlwqVbPehzj3otf9ttPTyvW3wxNZr)**. Você escolhe o plano mensal ou o anual. A cobrança é feita pelo Polar.
2. **Procure a chave de licença no e-mail** que você usou na compra. Ela também fica em **Minhas compras** (<https://polar.sh/lmu-narrador/portal>): entre com o mesmo e-mail e o Polar manda um código para ele.
3. No app, abra a aba **Licença**.
4. **Cole a chave** no campo (ele aparece mascarado) e clique em **Ativar**.
5. A aba passa a mostrar **"Licença ativa neste computador"**. A IA e a voz que você configurou voltam a funcionar a partir da próxima fala, sem reiniciar o app.

> Para o app falar você ainda precisa da sua chave do Fish Audio e de uma voz escolhida (seção 6). Para a IA escrever as falas, da sua chave do Gemini ou do DeepSeek (seções 3 a 5).

### Regras da licença

- **Um computador ativo por chave.** Para usar em outro PC, abra o app no primeiro e clique em **Desativar este computador** (precisa de internet). Depois ative a mesma chave no outro PC. Se o primeiro PC não existe mais (formatou, quebrou), libere a vaga você mesmo em **Minhas compras** e ative a chave no PC novo.
- **Colar de novo a chave que já está ativa** só avisa que ela já está ativa neste computador. Colar **outra** chave troca a licença, e a anterior é desativada deste computador.
- **Quando a assinatura termina** (cancelada ou vencida), a aba mostra **"vencida"** e o app fica mudo a partir da próxima fala. Uma linha de aviso aparece também na janela principal. Para voltar, renove em **Minhas compras** ou assine de novo pelo botão **Renovar/Assinar** da aba. A chave de uma compra nova chega por e-mail e também fica em **Minhas compras**: ative-a na aba.
- **Sem internet:** o app confere a licença a cada 6 horas e **aguenta até 7 dias** sem conseguir conferir. Depois disso ele mostra "Licença não confirmada" até voltar a ter internet, e então volta sozinho em alguns minutos.
- **Relógio do Windows:** voltar o relógio do computador invalida a licença até a próxima conferência online. Mantenha a hora automática ligada.
- O arquivo `licenca.dat`, na pasta do app, guarda o estado da licença. Ele fica preso ao seu computador. **Não edite, não copie para outro PC e não compartilhe**: ele contém a sua chave.

---

## 3. Chaves de API: o que são e onde colar

O app usa serviços de terceiros para a voz (Fish Audio) e para escrever as falas com IA. Cada serviço exige uma **chave de API pessoal**: uma senha que identifica a sua conta, **criada por você**. O uso é cobrado (ou consome a cota gratuita) **na sua conta**, não na minha.

| Para quê | Serviço | Obrigatório? |
|---|---|---|
| A voz do app | **Fish Audio** | **Sim**: sem ela o app fica mudo |
| Escrever as falas (a "IA") | **Gemini** (Google) **ou** DeepSeek | **Sim**: sem ela as falas não são escritas pela IA (sobram só falas prontas) |

**Onde colar:** aba **Chaves** do app. Há um bloco para cada serviço: cole a chave no campo e clique em **Salvar chaves**. O app mostra só os 4 últimos caracteres depois de salvar. As chaves ficam guardadas **só no seu computador**, no arquivo `chaves.toml`, dentro da pasta do app.

Regras de segurança:

- **Nunca compartilhe** uma chave de API nem o arquivo `chaves.toml`. Quem tem a chave gasta a sua conta.
- Se uma chave vazar, **apague-a no site do serviço** e crie outra.
- Prefira definir um **limite de gasto** na conta do serviço quando ele oferecer essa opção.

Os preços e as cotas gratuitas mudam com frequência: confira sempre no site de cada serviço.

---

## 4. Criar a chave do Gemini

O Gemini é o serviço de IA do Google. A chave é gerada no **Google AI Studio**.

**Tem plano gratuito.** O modelo que o app usa (Gemini Flash-Lite) não cobra nada no plano
gratuito, que tem limites de uso por minuto e por dia. No plano gratuito, o Google pode usar o
que é enviado (o texto dos eventos da corrida) para melhorar os produtos dele. No plano pago, o
uso é cobrado na sua conta Google.

1. Entre em **<https://aistudio.google.com/apikey>** com a sua conta Google.
2. Clique em **Create API key** (criar chave de API). Se pedir, escolha ou crie um projeto.
3. **Copie** a chave (ela começa com `AIza…`).
4. No app, aba **Chaves**, bloco **Gemini**: cole e clique em **Salvar chaves**.
5. Na aba **LLM**, escolha **Gemini**.

Documentação do Google sobre a chave: <https://ai.google.dev/gemini-api/docs/api-key>.
Preços e limites: <https://ai.google.dev/gemini-api/docs/pricing>.


---

## 5. Criar a chave do DeepSeek

O DeepSeek é uma alternativa ao Gemini para escrever as falas.

1. Crie uma conta em **<https://platform.deepseek.com>** e entre.
2. Abra a página de chaves: **<https://platform.deepseek.com/api_keys>**.
3. Clique em **Create new API key**, dê um nome (por exemplo "Narrador LMU") e **copie a chave na hora**: depois de criada ela **não é mostrada de novo**.
4. O DeepSeek costuma exigir **saldo na conta** (recarga pré-paga) para a chave funcionar. Se o app disser que a chave foi recusada ou que não há saldo, confira a página de cobrança da sua conta.
5. No app, aba **Chaves**, bloco **DeepSeek**: cole e clique em **Salvar chaves**.
6. Na aba **LLM**, escolha **DeepSeek**.

Documentação: <https://api-docs.deepseek.com/>.

Se o app disser "Licença necessária" ao escolher Gemini ou DeepSeek, a sua licença ainda não está ativa (seção 2).

---

## 6. A voz: Fish Audio

A voz do app é a do **Fish Audio**, um serviço de voz na internet. O narrador e o comentarista
falam pelo Fish, cada um com a sua voz, e os momentos mais fortes da corrida (acidente, líder
rodando, ultrapassagem, chegada) saem com emoção. Como o áudio é gerado nos servidores do Fish,
nada disso pesa no seu processador.

**Ela é obrigatória.** Sem a licença ativa, sem a chave do Fish ou sem uma voz escolhida, o app
fica mudo, e a janela principal mostra uma linha "Sem voz: ..." dizendo o que falta. A linha
some sozinha quando você resolve.

**O preço:** cada fala consome créditos da **sua conta** do Fish Audio, cobrados pelo tamanho do
texto (US$ 15 por milhão de bytes no modelo padrão, `s2.1-pro`). Com tudo ligado, uma hora de
corrida custa cerca de **US$ 1,21** (estimativa do próprio app, na aba **Vozes**).

### Como configurar o Fish Audio

1. Crie uma conta em **<https://fish.audio>** e coloque saldo para a API.
2. Já logado, abra **<https://fish.audio/app/developers/get-started/>** e clique em **Get your API key**. **Copie a chave na hora**: ela só é mostrada uma vez.
3. No app, aba **Chaves**, bloco **Fish Audio**: cole e clique em **Salvar chaves**.
4. Aba **Vozes**: em **Narrador**, clique em **Buscar** (com o campo vazio, ou digite um termo), ouça as opções com **▶ Amostra** (grátis) e escolha uma voz. Para o comentarista soar diferente, escolha **outra voz** em **Comentarista** (vazio = a mesma do narrador).
5. Clique em **Salvar**. Use o botão **Ouvir** para testar (ele gasta um pouco de crédito). Se falhar, ele mostra o motivo (por exemplo "chave recusada" ou "voz não encontrada").

Documentação do Fish Audio:

- Como obter a chave de API: <https://docs.fish.audio/developer-guide/getting-started/api-key>
- Preços e limites: <https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits>

> **Sobre as vozes:** o catálogo público do Fish pode ter imitações de pessoas reais feitas por terceiros. Por padrão o app mostra só as vozes licenciadas pelo Fish, mas a escolha da voz e o uso dela são responsabilidade de quem usa o app.

### Quanto gastar

Na aba **Vozes**, o botão **Editar eventos…** abre a tabela que decide **o que é falado**, por tipo de evento e por papel. No topo há presets:

| Preset | O que é falado | Custo aproximado |
|---|---|---|
| **Tudo** (padrão) | Narrador e comentarista, a transmissão inteira | ≈ US$ 1,21 por hora |
| **Narrador** | Todas as falas do narrador; o comentarista só nos eventos críticos | ≈ US$ 0,92 por hora |
| **Críticos** | Só o narrador, nos eventos críticos; o comentarista fica calado | ≈ US$ 0,26 por hora |

Um evento desmarcado não é falado. Para gastar menos, desmarque eventos frequentes (por exemplo Bandeira) ou limite as **falas por minuto**: o `rpm` em `[vozes.emocao]` (aba **Avançado**; padrão 20, `0` = sem limite). Não há limite diário. Uma fala que o Fish não entrega a tempo (rede, limite) é pulada e a narração segue.

## 7. Atualizar o app

Ao abrir, o app confere se existe uma versão nova e mostra um link na janela principal ("Versão X disponível — baixar"). A atualização é **manual**:

1. Baixe o `.zip` novo em [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases/latest).
2. Feche o app.
3. Extraia a versão nova **numa pasta nova** (não por cima da antiga: o `.zip` traz um `config.toml` padrão que apagaria as suas configurações). Depois **copie** da pasta antiga para a nova os seus arquivos `chaves.toml`, `config.toml` e `licenca.dat`.
4. Abra o app. Se a licença não for reconhecida, ative a chave de novo na aba **Licença**.
5. Quando tudo estiver funcionando, apague a pasta antiga.

Leia as notas de cada versão em [Releases](https://github.com/FelipeSSantos1/LMUNarrador/releases): quando uma versão muda algum valor do `config.toml` que você precise ajustar, isso aparece lá.

---

## 8. Problemas comuns

- **"LMU: aguardando o jogo".** Confira o *Enable Plugins* do jogo (seção 1), feche e abra o LMU por completo, e use o mesmo nível de permissão nos dois.
- **A aba Licença diz "Licença não confirmada".** Falta internet há mais de 7 dias, ou o relógio do Windows está errado. Conecte-se e confira a hora automática. O app tenta de novo sozinho.
- **"Esta licença já está ativa em outro computador".** Use **Desativar este computador** no outro PC, ou, se ele não existe mais, libere a vaga em **Minhas compras**.
- **"Licença necessária".** A assinatura não está ativa. Ative a chave (seção 2) ou renove.
- **A IA não fala, só fala pronta.** Falta a chave do Gemini/DeepSeek, a chave foi recusada, ou a conta não tem saldo/cota. Veja a aba **Chaves** e o indicador de LLM na janela principal.
- **O app não fala e a janela mostra "Sem voz: ...".** Falta a licença, a chave do Fish Audio ou a voz: a linha diz qual (seções 2 e 6).
- **Algumas falas somem.** Chave do Fish recusada, voz não encontrada, créditos acabando, internet instável ou `rpm` baixo. Teste com **Ouvir** na aba **Vozes**.
- **Não sai som no OBS.** Escolha o dispositivo do VB-Cable na aba **Geral** e reinicie o app.

Para outros problemas, abra uma *issue* aqui no repositório ou fale comigo no Discord: **https://discord.gg/M57WADguZ**. Se puder, anexe o arquivo da pasta `logs\` (ele não contém as suas chaves).

---

## 9. Privacidade

- As suas chaves de API ficam **só no seu computador**, em `chaves.toml`. O app não as envia para mim nem as grava em log.
- Para validar a licença, o app contata o **Polar** (`api.polar.sh`) e envia a **chave de licença** e o **nome do seu computador**. Nada além disso é enviado para a validação, e o app não guarda os seus dados de compra.
- Para escrever as falas, o app envia o **texto dos eventos da corrida** (posições, tempos, incidentes) ao serviço de IA que você escolheu, usando a **sua** chave e sujeito aos termos dele.
- Para a voz, o app envia o **texto de cada fala** ao **Fish Audio** (`api.fish.audio`), usando a **sua** chave e sujeito aos termos dele.
- O app não envia a sua telemetria do jogo para nenhum outro lugar.

---

*O Narrador LMU é um projeto independente de fã e não é afiliado nem endossado pela Studio 397, pela Motorsport Games ou pelo FIA WEC.*
