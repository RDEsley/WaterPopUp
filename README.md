<div align="center">

<img src="https://cdn-icons-png.flaticon.com/512/3105/3105807.png" width="100" alt="Water Icon"/>

# 💧 Water-Popup

**Um utilitário leve e eficiente em Python para notificações personalizadas no Windows.**

[![Python Version](https://img.shields.io/badge/python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Finalizado-25D366?style=for-the-badge)]()
[![Releases](https://img.shields.io/badge/Download-Releases-0969da?style=for-the-badge&logo=github)](https://github.com/RDEsley/WaterPopUp/releases)
[![Última Versão](https://img.shields.io/github/v/release/RDEsley/WaterPopUp?style=for-the-badge&label=%C3%9Altima%20vers%C3%A3o)](https://github.com/RDEsley/WaterPopUp/releases/latest)
[![Plataforma](https://img.shields.io/badge/Plataforma-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)]()

</div>

---

## 📚 Sumário

- [Sobre o Projeto](#sobre)
- [Recursos](#recursos)
- [Tecnologias Utilizadas](#tecnologias)
- [Instalação e Uso](#instalacao)
- [Guia completo](docs/GUIA.md)
- [Contribuindo](#contribuindo)
- [Licença](#licenca)
- [Desenvolvedor](#desenvolvedor)

---

<a id="sobre"></a>
## 📌 Sobre o Projeto

O **Water-Popup** é um utilitário de notificações personalizadas para Windows. Apesar do nome, ele não se limita a lembretes de hidratação: você define mensagem, visual, GIFs, áudio e frequência para qualquer tipo de lembrete pessoal ou profissional — desde "beba água" até "hora da pausa" ou "levante e alongue".

> 🎯 **Destaque:** empacotamento nativo em `.exe`, suporte real a múltiplos monitores e configuração 100% via interface gráfica. Ideal para deixar rodando junto com a inicialização do Windows.

### ⚡ Teste rápido (recomendado)

Para testar sem configurar ambiente Python, baixe o executável na página de Releases:

👉 **[Baixar Water Popup (.exe)](https://github.com/RDEsley/WaterPopUp/releases)**

👉 **[Baixar última versão (releases/latest)](https://github.com/RDEsley/WaterPopUp/releases/latest)**

Depois:
1. Abra a release mais recente.
2. Baixe o arquivo `.zip` ou `.exe`.
3. Extraia (se for `.zip`) e execute `waterpopup.exe`.

---

<a id="recursos"></a>
## ✨ Recursos

| Funcionalidade | Descrição |
|---|---|
| 🖼️ **Popups Dinâmicos** | Notificações visuais com cores aleatórias ou paletas temáticas (Pastel, Vibrante, Natureza, Escuro, Clássico). |
| 🎬 **Animações** | Entrada com vários efeitos: aleatório, deslizar (horizontal ou vertical), zoom (escala), bounce, elástico, cair, fade ou nenhum. |
| 📍 **Posição Configurável** | Canto fixo (superior/inferior × esquerdo/direito) ou **aleatório** a cada notificação. |
| 🔊 **Feedback Sonoro** | Reprodução de arquivos (`.mp3`, `.wav`, `.ogg`) — aleatório ou seleção personalizada. |
| ⏹️ **Áudio Inteligente** | Opção para parar o áudio quando o popup fechar (ideal para músicas longas). |
| ✏️ **Mensagem Personalizada** | Defina sua própria mensagem de notificação. |
| ⏱️ **Temporização** | Intervalo entre notificações (1–120 min) e duração do popup (3–60 seg). |
| 🪶 **Baixo Consumo** | Execução otimizada em segundo plano via *Threading*. |
| 📦 **Portabilidade** | Pronto para conversão em executável via PyInstaller. |
| ⚙️ **Configuração Persistente** | Preferências em `config.json`: pasta do app (ou do `.exe`) quando gravável; caso contrário `%AppData%\WaterPopUp`. Variável `WATERPOPUP_CONFIG_PATH` ou `--config-path` para forçar o arquivo. |

---

<a id="tecnologias"></a>
## 🛠️ Tecnologias Utilizadas

<div align="center">

| Tecnologia | Papel no Projeto |
|---|---|
| 🐍 **Python 3.8+** | Core do sistema e lógica de automação |
| 🎮 **Pygame** | Motor de áudio |
| 🪟 **Tkinter** | Janelas de notificação (popup) — texto e GIF |
| 🎨 **CustomTkinter** | Janela principal e tela de configurações |
| 🖼️ **Pillow** | Decodificação e redimensionamento de GIFs animados |
| 🖥️ **screeninfo** | Detecção de monitores para o modo tela cheia multi-monitor |
| 🧵 **Threading** | Cache de GIFs em disco preparado em segundo plano |

</div>

---

<a id="instalacao"></a>
## 🚀 Instalação e Uso

> Se seu objetivo é apenas testar/usar o app, prefira baixar em **[Releases](https://github.com/RDEsley/WaterPopUp/releases)**.

### Dependências

```bash
pip install -r requirements.txt
```

> Tkinter já vem incluído no Python. O arquivo `requirements.txt` fixa a versão do pygame para builds reproduzíveis.

### Executar com Python

```bash
# Clone o repositório
git clone https://github.com/RDEsley/WaterPopUp.git
cd WaterPopUp

# Instale as dependências
pip install -r requirements.txt

# Execute as notificações (popup no intervalo configurado)
python run.py

# Abrir configurações
python run.py --config
```

### 📖 Guia completo

Linha de comando, geração do `.exe`, releases verificadas, configurações, GIFs, multi-monitor e estrutura do projeto estão em **[docs/GUIA.md](docs/GUIA.md)**.

<a id="contribuindo"></a>
## 🤝 Contribuindo

Contribuições são muito bem-vindas! Se você tem uma ideia, encontrou um bug ou quer melhorar algo:

1. Faça um **fork** do repositório.
2. Crie uma branch para sua alteração: `git checkout -b feature/minha-melhoria`.
3. Commit suas mudanças: `git commit -m "feat: descreva sua melhoria"`.
4. Envie para o seu fork: `git push origin feature/minha-melhoria`.
5. Abra um **Pull Request** explicando o que foi feito.

🐛 **Encontrou um bug ou tem uma sugestão?** Abra uma [issue](https://github.com/RDEsley/WaterPopUp/issues) descrevendo o problema ou a ideia com o máximo de detalhes possível.

---

<a id="licenca"></a>
## ⚖️ Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<a id="desenvolvedor"></a>
## 👨‍💻 Desenvolvedor

<div align="center">

<img src="https://github.com/RDEsley.png" width="100" style="border-radius:50%" alt="Richard Esley"/>

💻 **Richard Esley**

*Desenvolvedor Full Stack | UI/UX*

[![Portfólio](https://img.shields.io/badge/Portfólio-25D366?style=for-the-badge&logo=vercel&logoColor=white)](https://richardesley-dev.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/RDEsley)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/richardesley/)

</div>

---

<div align="center">

*⭐ Se este projeto foi útil pra você, considere deixar uma estrela no repositório! ⭐*

Feito com 💙 e bastante café por [Richard Esley](https://github.com/RDEsley)

</div>
