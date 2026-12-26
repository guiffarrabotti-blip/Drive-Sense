# DriveSense

Protótipo educacional de monitoramento de atenção do motorista com visão computacional. O sistema analisa a imagem de uma câmera, identifica sinais de sonolência e distração e organiza eventos em painéis de acompanhamento de viagens e frotas.

**Contexto:** projeto desenvolvido para uma feira de ciências e tecnologia.

> O DriveSense é um protótipo experimental. Não é um dispositivo de segurança veicular e não substitui a atenção do motorista.

## Funcionalidades

- Monitoramento por câmera com indicadores de atenção e alertas.
- Painel do motorista com linha do tempo e resumo da viagem.
- Gestão de veículos, viagens e relatórios no painel de administração.
- Calibração individual dos parâmetros de detecção.
- Comandos de setas por gestos de mão e integração opcional com Arduino Uno.
- Modo simulado para demonstrações sem webcam.

## Tecnologias

| Componente | Tecnologia |
| --- | --- |
| Backend | Python, Flask |
| Visão computacional | OpenCV, MediaPipe |
| Interface | HTML, CSS, JavaScript, Chart.js |
| Dados | SQLite |
| Hardware opcional | Arduino Uno, comunicação serial |

## Estrutura

O código está no arquivo `drivesense-github.zip`, dentro da pasta `drivesense/`.

```text
drivesense/
├── backend/        # Aplicação, detecção, calibração e dados
│   └── models/     # Modelos do MediaPipe
├── frontend/       # Páginas e recursos da interface
├── arduino/        # Projeto para Arduino Uno
├── database/       # Dados locais gerados pela aplicação
├── requirements.txt
└── README.md
```

## Executar localmente

### Requisitos

- Python 3.10 a 3.12
- Webcam para monitoramento real
- Arduino Uno, opcional para a integração com LEDs

Extraia o ZIP e entre na pasta `drivesense/`. Crie um ambiente virtual e instale as dependências.

**Windows**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python backend/app.py
```

**Linux ou macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python backend/app.py
```

Para uma demonstração sem câmera, inicie com `python backend/app.py --sim`.

Os modelos do MediaPipe ficam em `backend/models/`. O modelo da mão pode ser baixado automaticamente na primeira execução. Caso os modelos estejam ausentes, consulte os links de download no README incluído no ZIP.

Abra no navegador o endereço exibido pelo servidor.

## Navegação

| Rota | Descrição |
| --- | --- |
| `/` | Página de apresentação |
| `/app` | Painel do motorista |
| `/viagem` | Histórico e detalhes das viagens |
| `/admin` | Administração de frota, câmera e calibração |
| `/login` | Acesso de clientes |

No painel de administração é possível selecionar a câmera, testar a fonte e ajustar a calibração. O modo de demonstração utiliza dados de GPS simulados.

## Arduino

O sketch está em `arduino/drivesense/drivesense.ino`. Abra-o na Arduino IDE e carregue-o na placa Uno. A integração é opcional e permite visualizar os estados por LEDs. Feche o Monitor Serial da IDE antes de iniciar a aplicação.

## Limitações e privacidade

A detecção depende da iluminação, do posicionamento da câmera e da calibração. O FleetScore é experimental e não avalia a capacidade de dirigir. Mapas e alguns recursos gráficos dependem de conexão com a internet.

A opção de foto de evento pode armazenar imagens do motorista localmente. Obtenha consentimento antes de usar a câmera com outras pessoas e apague as imagens após a demonstração.
