# VG Discord Bot

Desenvolvido por **baieu666**.

Bot em Python para comunidades no Discord. O VG recebe novos membros, ajuda a equipe a moderar canais e traz ferramentas para mesas de RPG, de rolagens com modificadores à criação de personagens e missões.

**Em desenvolvimento** · Python 3.10+ · discord.py · SQLite

## Usar no Discord

Com o bot online, envie `!ajuda` em um canal de texto e selecione uma categoria no menu. Os 39 comandos personalizados usam o prefixo `!`.

| Experimente | O que acontece |
| --- | --- |
| `!perfil` | Mostra seu perfil no servidor. |
| `!enquete Vamos jogar no sábado?` | Abre uma votação com reações de 👍 e 👎. |
| `!dadorpg 2d6+3` | Rola dois dados de seis lados, soma três e mostra cada rolagem e o total. |
| `!lembrar 15 Começar a sessão` | Menciona você no mesmo canal após 15 minutos. O bot precisa continuar em execução. |

### Comandos por módulo

| Módulo | Comandos |
| --- | --- |
| Gerais | `!ping`, `!oi`, `!eco`, `!info`, `!avatar`, `!perfil`, `!servidor` |
| Utilitários | `!ajuda`, `!hora`, `!lembrar`, `!enquete` |
| Moderação e denúncias | `!anunciar`, `!limpar`, `!slowmode`, `!timeout`, `!denunciar`, `!trancar`, `!destrancar` |
| Diversão | `!jokenpo`, `!dado`, `!bola8`, `!escolher`, `!sortear`, `!calcular` |
| RPG | `!dadorpg`, `!atributos`, `!modificador`, `!dano`, `!vantagem`, `!desvantagem`, `!cura`, `!resistencia`, `!npc`, `!tesouro`, `!missao`, `!monstro`, `!evento`, `!iniciativa`, `!teste` |

Ao entrar um membro, o VG tenta enviar as boas-vindas e atribuir o cargo automático. O log registra o resultado de cada ação. Quando alguém sai, o bot envia o aviso ao canal de saída e registra o evento.

**Denúncias:** `!denunciar @membro motivo` encaminha os dados ao canal de logs. A mensagem original, incluindo o motivo, permanece visível para quem tem acesso ao canal onde o comando foi usado.

## Instalar no Windows

Você precisa de Git, Python 3.10 ou superior e uma aplicação com bot no Discord. No PowerShell, clone o projeto e instale as dependências:

```powershell
git clone https://github.com/baieu666/VGD-Discord-Bot.git
cd VGD-Discord-Bot
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz do repositório e coloque nele o token da aplicação. Guarde o token apenas no ambiente em que o bot vai rodar.

```dotenv
DISCORD_TOKEN=seu_token_aqui
```

### Configurar o servidor

1. No [Discord Developer Portal](https://discord.com/developers/applications), abra a aplicação. Em **Bot → Privileged Gateway Intents**, ative **Server Members Intent** e **Message Content Intent**.
2. Adicione o bot ao servidor de teste. Nos canais usados por ele, permita ver o canal, enviar mensagens, ler o histórico, inserir links e adicionar reações. Para usar os recursos de moderação, confira também as permissões de gerenciar mensagens, canais e cargos e de moderar membros.
3. Posicione o cargo do bot acima do cargo automático e dos membros que ele deverá moderar.
4. Substitua os IDs abaixo pelos do seu servidor. A configuração atual é feita nos arquivos Python.

| Arquivo | Configuração |
| --- | --- |
| [bot.py](bot.py) | `CANAL_BOAS_VINDAS_ID`, `CANAL_SAIDA_ID` e `CARGO_AUTOMATICO_ID` |
| [config.py](config.py) | `LOGS_CHANNEL_ID`, usado nos eventos e nas denúncias |

### Iniciar

```powershell
.\.venv\Scripts\python.exe bot.py
```

Quando o terminal indicar que o bot se conectou, envie `!ping` e `!ajuda` no Discord. Use `Ctrl+C` no terminal para encerrar.

## Persistência e limites

- **Canais trancados.** O VG salva em `bloqueios.sqlite3` a permissão original de envio e a restaura ao destrancar o canal. Ao mudar de instalação, preserve esse arquivo na raiz do projeto.
- **Lembretes.** Aceitam de 1 a 1.440 minutos e ficam em memória. Reiniciar o processo descarta os lembretes pendentes.
- **Intervalos de uso.** Uma enquete a cada 30 segundos por canal, uma denúncia a cada 60 segundos por membro em cada servidor e um sorteio a cada 10 segundos por servidor. Os contadores reiniciam com o processo.

## Organização do código

[bot.py](bot.py) inicia o cliente, carrega as extensões e trata eventos e erros gerais. Os comandos ficam em cinco módulos dentro de [cogs/](cogs/). Em [utils/](utils/) ficam a validação de texto e o acesso ao banco de bloqueios.

## Estado do projeto

Já houve relatos de testes manuais de timeout e de bloqueio e desbloqueio de canais. A próxima verificação é acompanhar a entrada e a saída de um membro em um servidor de teste e conferir a mensagem de boas-vindas, o cargo atribuído e os registros nos canais corretos.

As próximas melhorias previstas incluem configuração por servidor, formulário privado para denúncias, lembretes persistentes e comandos de barra. A versão continua em desenvolvimento até a validação das funcionalidades no Discord.
