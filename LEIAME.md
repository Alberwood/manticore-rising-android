<h1 align="center">Galaxy on Fire – Manticore RISING · Android</h1>

<p align="center">
  A prequela do Galaxy on Fire 3, exclusiva da Apple TV, rodando nativamente em celulares e tablets Android.
</p>

<p align="center">
  <a href="https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536"><img src="https://img.shields.io/badge/Discord-The%20Kaamo%20Club-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/Alberwood/manticore-rising-android/releases"><img src="https://img.shields.io/github/downloads/Alberwood/manticore-rising-android/total?color=brightgreen" alt="Downloads"></a>
  <a href="https://github.com/Alberwood/manticore-rising-android/releases/latest"><img src="https://img.shields.io/github/v/release/Alberwood/manticore-rising-android" alt="Release"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Alberwood/manticore-rising-android/releases/latest">⬇ Baixe a última versão</a></b>
</p>

> 🇺🇸 English version: [README.md](README.md)

Sobre
----------------

O **Galaxy on Fire – Manticore RISING** foi lançado pela Deep Silver FISHLABS somente para Apple TV. Este projeto é um
**loader**: um app Android que roda a versão original de Apple TV do jogo no seu aparelho, com som, música, vídeos,
legendas, salvamento e controles de toque.

**O APK não contém o jogo.** Você precisa da sua própria cópia, obtida legalmente, do app de Apple TV (versão 1.0.17)
e dos arquivos de dados do jogo (veja [Instalação](#instalação)).

Recursos
----------------

### Jogo
- Capítulos da história e modo Sobrevivência, dos menus às missões.
- Vídeos (abertura e cutscenes) com legendas.
- Progresso salvo no aparelho.
- **60 fps** nas missões (30 fps opcional, como na Apple TV); sem câmera lenta quando a taxa de quadros cai.
- **Naves inimigas mais lentas** (metade da velocidade original por padrão, ajustável), na história e no Sobrevivência,
  para ficar mais fácil acompanhar e acertar.

### Controles
- Modo **Joystick** (padrão): controles na tela no estilo do Galaxy on Fire 3, exibidos só durante o voo.
- Modo **Siri Remote** (padrão na TV Android): incline o aparelho para pilotar e arraste para turbo, freio e giros, como na Apple TV.
- Controles Bluetooth/USB funcionam.
- Toque direto nos botões e listas do próprio jogo nos menus.
- Pilotagem ajustada para o analógico da tela (separadamente a 60 e a 30 fps) e para controles físicos.
- Botão **Voltar** na tela nos menus; a tecla Voltar do Android também funciona.

### Extras
- Idiomas do jogo: English, Deutsch, Français, Italiano, Español e uma tradução não oficial para o **português do Brasil**.
- Capturas de tela no Pausar Ação, salvas na galeria.
- As missões carregam mais rápido depois da primeira vez, e o jogo usa bem menos memória do que usaria num port direto.
- Música e vídeos pausam quando você sai do app e continuam quando você volta.
- Em aparelhos de TV Android de 64 bits o jogo aparece na tela inicial da TV com banner próprio.

Requisitos
----------------

- Android 8.0 ou mais novo.
- **Android de 64 bits em ARM** (`arm64-v8a` entre as ABIs suportadas). Aparelhos sem suporte a 32 bits funcionam.
  Processador de 64 bits não basta: muitos sticks e TV boxes rodam Android de 32 bits (por exemplo o Xiaomi TV Stick 4K)
  e neles o APK aparece como não compatível. Confira num app como o AIDA64 (Processador → ABIs suportadas) ou com
  `adb shell getprop ro.product.cpu.abilist`.
- Espaço livre para o jogo extraído e mais algumas centenas de MB de cache (na primeira abertura, a cópia compactada e a
  extraída ocupam espaço ao mesmo tempo).
- A sua própria cópia dos arquivos do jogo:
  - o app de Apple TV **1.0.17** (`gofmanticore.app`, em `.zip` ou pasta), ou um `.ipa` completo;
  - o pacote de recursos **`asset_pack01.tin`** (naves, cenários e cutscenes; cerca de 351 MB);
  - o banco de dados do jogo **`data.tin`** (falta em algumas cópias do app).

Instalação
----------------

1. Baixe o APK da [última versão](https://github.com/Alberwood/manticore-rising-android/releases/latest) e instale.
2. Crie a pasta `ManticoreRising` no armazenamento interno do aparelho e copie os arquivos do jogo para ela
   (compactados ou soltos).
3. Abra o app e permita o acesso aos arquivos.
4. A primeira abertura extrai os arquivos, o que pode levar alguns minutos. Depois de uma extração completa, os arquivos
   `.zip`/`.ipa` são **apagados** para liberar espaço; guarde uma cópia em outro lugar.
5. A primeira vez que cada missão carrega leva cerca de 20 segundos; depois, cerca de 8 segundos.

Configurações
----------------

**Toque longo no ícone do app → Configurações.**

| Opção | O que faz | Padrão |
|---|---|---|
| Idioma do jogo | Automático (segue o sistema), English, Deutsch, Français, Italiano, Español, Português (Brasil) | Automático |
| Controles | Joystick ou Siri Remote | Joystick (Siri Remote na TV Android) |
| Taxa de quadros | 60 ou 30 fps nas missões (os menus de fora sempre rodam a 30) | 60 fps |
| Depuração | Grava um log para relatar problemas | Desligado |

### Opções avançadas (`ManticoreRising/config.txt`)

| Opção | O que faz | Padrão |
|---|---|---|
| `enemy_speed` | Velocidade das naves inimigas, de `0.5` a `1.0` (`1` = original) | `0.50` |
| `stick_curve`, `stick_smooth` | Curva de resposta e suavização (segundos) do analógico da tela a 60 fps | `1.50`, `0.10` |
| `stick_smooth_30fps`, `stick_gain_30fps` | Suavização e giro máximo do analógico da tela a 30 fps | `0.15`, `0.75` |
| `pad_curve`, `pad_smooth`, `pad_gain` | O mesmo para controles físicos | `2.20`, `0.15`, `0.85` |

Controles
----------------

### Modo Joystick (na tela)

| Onde | Ação |
|---|---|
| Metade esquerda da tela | Pilotar (o analógico aparece onde você toca) |
| Metade direita, toque | Atirar |
| Metade direita, segurar e arrastar | Cima = turbo, baixo = freio, esquerda/direita = giros |
| Botão de item | Usar o item atual |
| Botão de pausa (canto superior esquerdo) | Menu de pausa |
| Voltar (canto inferior esquerdo) | Voltar nos menus; sair do jogo no menu inicial |
| Pausar Ação | Botões Voltar e captura de tela |

### Com controle

| Botão | Ação |
|---|---|
| Analógico esquerdo | Pilotar |
| RT ou A | Atirar |
| LT ou B | Usar item |
| Analógico direito | Cima = turbo, baixo = freio, esquerda/direita = giros |
| Start | Pausa |
| Select/Options | Captura de tela (Pausar Ação) |

Pastas
----------------

| Pasta | Conteúdo |
|---|---|
| `ManticoreRising/` | Coloque os arquivos do jogo aqui. |
| `ManticoreRising/app/` | O jogo extraído. |
| `ManticoreRising/config.txt` | Configurações do loader. |
| `ManticoreRising/userdefaults.txt` | O seu progresso. **Faça backup** para não perder o save. |
| `ManticoreRising/logs/` | Logs (só com a Depuração ligada). |
| `Pictures/Manticore RISING/` | Capturas de tela. |

**Limpar dados** nas configurações de apps do Android só remove os caches (eles são refeitos nos próximos carregamentos); o
seu progresso continua em `userdefaults.txt`.

Limitações conhecidas
----------------

- Game Center, conquistas e placares não funcionam (o botão fica escondido).
- As vozes são só em inglês.
- Num Snapdragon 865 as ondas mais pesadas do Sobrevivência rodam a cerca de 45–50 fps na opção de 60 fps.
- Ainda não testado em aparelhos de TV Android, aparelhos com pouca RAM ou outras proporções de tela.

Relatando problemas
----------------

Abra uma [issue](https://github.com/Alberwood/manticore-rising-android/issues) ou pergunte no servidor do Discord, e informe:

- modelo do aparelho e versão do Android;
- versão do loader;
- o que aconteceu e como repetir (capturas de tela ajudam);
- o log: ligue **Configurações → Depuração**, repita o problema e mande o arquivo mais novo de `ManticoreRising/logs`.

Agradecimentos
----------------

- **Deep Silver FISHLABS**, pelo Galaxy on Fire – Manticore RISING.
- À **comunidade Galaxy on Fire no Discord** — [The Kaamo Club](https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536) — pelo apoio e pelos testes.
- Ao **Eight**, por ter cedido o jogo para estudo.
- **Alberwood**, autor do loader.

---

<sub>Galaxy on Fire e Manticore são marcas da Deep Silver FISHLABS / Koch Media GmbH. Este projeto não é afiliado,
endossado nem patrocinado por elas e não distribui nenhum arquivo do jogo. Os autores não promovem nem apoiam a pirataria:
use a sua própria cópia do jogo, obtida legalmente.</sub>
