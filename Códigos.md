# Tela Main Dart


```Dart
import 'package:flutter/material.dart';
// Importando as telas personalizadas
import 'jogo.dart';
import 'desenvolvedora.dart';
import 'Ajuda.dart';
import 'music.dart';
import 'Historia.dart';
import 'Personagem.dart';

void main() {
  runApp(FZeroApp()); // Inicializa o aplicativo F-ZERO
}

// Define a classe principal do aplicativo
class FZeroApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // MaterialApp define as características principais do app
    return MaterialApp(
      title: 'F-ZERO', // Título do aplicativo
      home: FZeroHomePage(), // Define a página inicial do app
    );
  }
}

// Define a tela principal (Home Page) do aplicativo
class FZeroHomePage extends StatelessWidget {
  // Função para criar os botões de ícones na barra de navegação
  Widget buildIconButton(BuildContext context, IconData icon, String route) {
    return Container(
      width: 60,
      height: 60,
      decoration: BoxDecoration(
        shape: BoxShape.circle, // Define o botão como circular
        gradient: RadialGradient(
          colors: [
            Colors.yellow, // Cor amarela no centro
            Color(0xffd20f98), // Cor rosa nas bordas
          ],
        ),
      ),
      child: IconButton(
        icon: Icon(icon, color: Colors.black), // Ícone dentro do botão
        onPressed: () {
          // Verifica qual rota foi clicada e navega para a tela correspondente
          if (route == '/jogo') {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => JogoScreen()),
            );
          } else if (route == '/desenvolvedora') {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => DesenvolvedoraScreen()),
            );
          } else if (route == '/Ajuda') {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => Ajuda()),
            );
          } else if (route == '/music') {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => MusicScreen()),
            );
          } else if (route == '/Historia') {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => StoryScreen()),
            );
          }
        },
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // Scaffold define a estrutura visual básica da tela
      body: Container(
        decoration: BoxDecoration(
          // Adiciona um fundo com gradiente
          gradient: LinearGradient(
            colors: [Color(0xFF2E003E), Color(0xFF8B2283)],
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
          ),
        ),
        child: Column(
          children: <Widget>[
            Expanded(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: <Widget>[
                  SizedBox(height: 90), // Espaço no topo da tela
                  Text(
                    'F-ZERO', // Título do aplicativo
                    style: TextStyle(
                      fontSize: 60, // Tamanho do texto
                      fontWeight: FontWeight.bold, // Negrito
                      color: Colors.white, // Cor branca
                      shadows: [
                        Shadow(
                          offset: Offset(-2, -2), // Sombra no texto
                          color: Colors.black,
                        ),
                        Shadow(
                          offset: Offset(2, 2),
                          color: Colors.black,
                        ),
                      ],
                    ),
                  ),
                  SizedBox(height: 20), // Espaço entre o título e a imagem
                  GestureDetector(
                    onTap: () {
                      // Ao clicar, navega para a tela de Personagem
                      Navigator.push(
                        context,
                        MaterialPageRoute(builder: (context) => Personagem()),
                      );
                    },
                    child: Image.network(
                      'https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/a3fd0e13-1b89-4522-8a17-a45cbd2f152f/d5dd7f6-bbdb886e-ce3a-495a-9ec9-285ee54de353.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcL2EzZmQwZTEzLTFiODktNDUyMi04YTE3LWE0NWNiZDJmMTUyZlwvZDVkZDdmNi1iYmRiODg2ZS1jZTNhLTQ5NWEtOWVjOS0yODVlZTU0ZGUzNTMucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.wsLiCFZBotQ81nvOyCH2Hwmk1dss4iIcM4Ud5jyB9es',
                      height: 150, // Altura da imagem
                    ),
                  ),
                ],
              ),
            ),
            // Barra de navegação inferior com os ícones de navegação
            Container(
              padding: EdgeInsets.symmetric(vertical: 20),
              color: Color.fromARGB(255, 134, 133, 129), // Cor da barra
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceAround,
                children: <Widget>[
                  // Botões com ícones que navegam para diferentes páginas
                  buildIconButton(context, Icons.help, '/Ajuda'),
                  buildIconButton(context, Icons.book, '/Historia'),
                  buildIconButton(context, Icons.gamepad, '/jogo'),
                  buildIconButton(context, Icons.headset, '/music'),
                  buildIconButton(context, Icons.people, '/desenvolvedora'),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```


# Tela de ajuda

```Dart
import 'package:flutter/material.dart';

class Ajuda extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Color.fromARGB(255, 134, 133, 129), // Cor do AppBar
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.yellow), // Ícone de voltar
          onPressed: () {
            Navigator.pop(context); // Retorna à tela anterior
          },
        ),
      ),
      body: Container(
        // Fundo com gradiente
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [
              Color(0xFF2E003E),
              Color(0xFF8B2283)
            ], // Cores do gradiente
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
          ),
        ),
        child: Center(
          // Centraliza os elementos na tela
          child: Column(
            mainAxisAlignment:
                MainAxisAlignment.center, // Alinhamento vertical ao centro
            children: [
              Icon(
                Icons.help_outline, // Ícone de ajuda
                size: 100, // Tamanho do ícone
                color: Colors.black, // Cor do ícone
              ),
              SizedBox(height: 20), // Espaçamento entre o ícone e o texto
              Text(
                'Dicas',
                style: TextStyle(
                  fontSize: 30, // Tamanho da fonte
                  fontWeight: FontWeight.bold, // Texto em negrito
                  color: Colors.white, // Cor do texto
                ),
              ),
              SizedBox(
                  height: 20), // Espaçamento entre o título e o texto de dicas
              Text(
                'Tenha atenção à pista\nEvite os obstáculos', // Texto das dicas
                textAlign: TextAlign.center, // Alinhamento do texto ao centro
                style: TextStyle(
                  fontSize: 20, // Tamanho da fonte do texto
                  color: Colors.yellow, // Cor do texto
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

# Tela desenvolvedora
```Dart
import 'package:flutter/material.dart';

class DesenvolvedoraScreen extends StatelessWidget {
  const DesenvolvedoraScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // AppBar com cor de fundo cinza e título personalizado
      appBar: AppBar(
        backgroundColor: Colors.grey,
        title: Text(
          'Informações da Desenvolvedora', // Título da AppBar
          style: TextStyle(color: Colors.yellow), // Cor do texto da AppBar
        ),
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.yellow), // Ícone de voltar
          onPressed: () {
            Navigator.pop(context); // Volta para a tela anterior
          },
        ),
      ),
      body: Container(
        // Fundo com gradiente vertical
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [Color(0xFF2E003E), Color(0xFF8B2283)],
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
          ),
        ),
        child: Center(
          child: Column(
            mainAxisAlignment:
                MainAxisAlignment.center, // Centraliza os itens verticalmente
            children: <Widget>[
              // Avatar circular com um ícone representando a empresa
              CircleAvatar(
                radius: 50, // Tamanho do avatar
                backgroundColor: Colors.transparent, // Fundo transparente
                child: Icon(Icons.business,
                    size: 80, color: Colors.yellow), // Ícone da empresa
              ),
              SizedBox(height: 30), // Espaço entre o avatar e o próximo item

              // Título "Desenvolvedora"
              Text(
                'Desenvolvedora',
                style: TextStyle(
                  color: Colors.yellow,
                  fontSize: 28,
                  fontWeight: FontWeight.bold, // Título em negrito
                ),
              ),

              SizedBox(
                  height: 20), // Espaço entre o título e o texto informativo

              // Texto explicativo sobre a empresa
              Padding(
                padding: const EdgeInsets.symmetric(
                    horizontal: 20.0), // Espaçamento lateral
                child: Text(
                  'Empresa: F-Zero é uma série de jogos eletrônicos de corrida futurísticos originalmente criada pela Nintendo Entertainment Analysis & Development e mais tarde desenvolvida por diversas outras companhias e publicada pela Nintendo.',
                  style: TextStyle(
                    color: Colors.yellow, // Cor do texto
                    fontSize: 18, // Tamanho da fonte
                  ),
                  textAlign: TextAlign.center, // Centraliza o texto
                ),
              ),

              SizedBox(height: 20), // Espaço entre o texto da empresa e a data

              // Texto que exibe a data de criação da série
              Text(
                'Data de criação: 21/09/1990',
                style: TextStyle(
                  color: Colors.yellow, // Cor do texto
                  fontSize: 18,
                  height:
                      1.5, // Altura da linha, melhora o espaçamento vertical do texto
                ),
                textAlign: TextAlign.center, // Centraliza o texto
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```
# Tela História
```Dart
import 'package:flutter/material.dart';

// Definindo a classe StoryScreen que extende StatelessWidget para criar uma tela estática
class StoryScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // AppBar com uma cor de fundo personalizada e um botão de retorno
      appBar: AppBar(
        backgroundColor:
            Color.fromARGB(255, 134, 133, 129), // Cor de fundo do AppBar
        leading: IconButton(
          icon: Icon(Icons.arrow_back,
              color: Colors.yellow), // Ícone do botão de voltar
          onPressed: () {
            Navigator.pop(
                context); // Navega para a tela anterior ao pressionar o botão
          },
        ),
      ),
      // Corpo da tela
      body: Container(
        // Adiciona um gradiente de fundo ao container
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [
              Color(0xFF2E003E),
              Color(0xFF8B2283)
            ], // Cores do gradiente
            begin: Alignment.topCenter, // Início do gradiente
            end: Alignment.bottomCenter, // Fim do gradiente
          ),
        ),
        child: Center(
          child: Column(
            mainAxisAlignment:
                MainAxisAlignment.center, // Alinha os widgets no centro da tela
            children: [
              // Ícone de livro no centro da tela
              Icon(Icons.book, size: 100, color: Colors.black),
              SizedBox(height: 20), // Espaçamento entre o ícone e o texto
              // Texto com o título da história
              Text(
                'História',
                style: TextStyle(
                  fontSize: 30, // Tamanho da fonte
                  fontWeight: FontWeight.bold, // Peso da fonte
                  color: Colors.white, // Cor da fonte
                ),
              ),
              SizedBox(
                  height:
                      20), // Espaçamento entre o título e o texto da história
              Padding(
                padding: const EdgeInsets.symmetric(
                    horizontal:
                        20.0), // Espaçamento horizontal ao redor do texto
                child: Text(
                  'No ano de 2560 o grande contato com formas de vida alienígenas fez alguns magnatas criar um evento equiparável à Fórmula 1, mas em escala intergalática.', // Texto da história
                  textAlign: TextAlign.center, // Alinhamento do texto
                  style: TextStyle(
                    fontSize: 20, // Tamanho da fonte
                    fontWeight: FontWeight.bold, // Peso da fonte
                    color: Colors.yellow, // Cor da fonte
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```

# Tela Jogo
```Dart
import 'dart:html'; // Importa bibliotecas nativas do Dart para web (não usada diretamente neste código)

import 'package:flutter/material.dart'; // Importa o pacote Flutter para criar a interface do usuário

class JogoScreen extends StatelessWidget {
  // Lista de consoles, com URLs de imagens e datas de lançamento
  final List<Map<String, String>> consolesList = [
    {
      'console': 'Super Nintendo Entertainment System (SNES)',
      'imageUrl':
          'https://www.dropbox.com/scl/fi/8m5jqk202dtrl6wjxnxgp/SNES-Mod1-Console-Set-removebg-preview.png?rlkey=z25h3u98cu6cjyoybjp3ngeg5&st=v4in3ch1&raw=1',
      'releaseDate': '21 de novembro de 1990',
    },
    {
      'console': 'Nintendo 64',
      'imageUrl':
          'https://www.dropbox.com/scl/fi/pnsoniyqi7zm8n89zxqwa/N64-Console-Set-removebg-preview.png?rlkey=n39aqxuqrcid8mkalsmclmkvg&st=0rz965hz&raw=1',
      'releaseDate': '23 de junho de 1996',
    },
    {
      'console': 'Nintendo GameCube',
      'imageUrl':
          'https://www.dropbox.com/scl/fi/aysmke6sfj1lkumftll20/GameCube-Console-Set-removebg-preview.png?rlkey=0vh54fkgmpson8xygwe0mxmlb&st=69w828wc&raw=1',
      'releaseDate': '14 de setembro de 2001',
    },
    {
      'console': 'Game Boy Advance',
      'imageUrl':
          'https://www.dropbox.com/scl/fi/fms7ko2dxsfr7xt6duuu8/Nintendo-Game-Boy-Advance-Purple-FL-removebg-preview.png?rlkey=81lf7d8wgsg14qfl9r43tjeh5&st=iylbbgpg&raw=1',
      'releaseDate': '21 de março de 2001',
    },
    {
      'console': 'Nintendo Switch',
      'imageUrl':
          'https://www.dropbox.com/scl/fi/l9hjmechjx40qjmk478jp/61-HKEUNy-L-removebg-preview.png?rlkey=qnedv8iue9hq9xugy5sxi233a&st=a6bz5di6&raw=1 ',
      'releaseDate': '3 de março de 2017',
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // Estrutura básica da tela do Flutter
      appBar: AppBar(
        title: Text('Consoles e Datas de Lançamento e Relançamento'),
        backgroundColor: Color.fromARGB(255, 134, 133, 129), // Cor de fundo do AppBar
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.yellow), // Ícone de voltar
          onPressed: () {
            Navigator.pop(context); // Retorna à tela anterior
          },
        ),
      ),
      body: Container(
        // Fundo com gradiente para o corpo da tela
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [Color(0xFF2E003E), Color(0xFF8B2283)], // Cores do gradiente
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
          ),
        ),
        child: Column(
          children: [
            SizedBox(height: 20), // Espaçamento no topo da tela
            Text(
              'Consoles Disponíveis',
              style: TextStyle(
                fontSize: 24,
                color: Colors.white, // Cor do texto
                fontWeight: FontWeight.bold, // Negrito
              ),
            ),
            SizedBox(height: 10), // Espaçamento entre o título e a lista
            Expanded(
              // Cria uma lista de consoles
              child: ListView.builder(
                itemCount: consolesList.length, // Número de itens na lista
                itemBuilder: (context, index) {
                  // Para cada console, obtém suas informações
                  String console = consolesList[index]['console']!;
                  String imageUrl = consolesList[index]['imageUrl']!;
                  String releaseDate = consolesList[index]['releaseDate']!;

                  return Padding(
                    // Adiciona espaçamento em torno de cada item da lista
                    padding: const EdgeInsets.symmetric(
                        vertical: 10.0, horizontal: 20.0),
                    child: Column(
                      children: [
                        // Nome do console
                        Text(
                          console,
                          style: TextStyle(
                            fontSize: 18,
                            color: Colors.white, // Cor do nome do console
                            fontWeight: FontWeight.bold, // Negrito
                          ),
                        ),
                        SizedBox(height: 10), // Espaçamento entre o nome e a imagem

                        // Imagem do console
                        Image.network(
                          imageUrl, // URL da imagem do console
                          width: 200,
                          height: 100,
                          fit: BoxFit.contain, // Ajusta a imagem para caber dentro da caixa
                        ),
                        SizedBox(height: 10), // Espaçamento entre a imagem e a data

                        // Data de lançamento do console
                        Text(
                          'Data de Lançamento: $releaseDate',
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.white, // Cor do texto da data
                          ),
                        ),
                        SizedBox(height: 20), // Espaçamento entre os consoles
                      ],
                    ),
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}

```

# Tela Music
```Dart
import 'package:flutter/material.dart';
import 'package:audioplayers/audioplayers.dart';

class MusicScreen extends StatefulWidget {
  @override
  _MusicScreenState createState() => _MusicScreenState();
}

class _MusicScreenState extends State<MusicScreen> {
  final AudioPlayer _audioPlayer =
      AudioPlayer(); // Instância do player de áudio
  bool isPlaying = false; // Indica se uma música está tocando
  String currentMusicUrl = ''; // URL da música atual

  // Lista de músicas com URLs e títulos
  final List<Map<String, String>> musicList = [
    {
      'title': 'Mute City',
      'url':
          'https://www.dropbox.com/scl/fi/iu9blhrigdggs47yn190z/360ytmp3.com_192kbps-f-zero-mute-city-super-nintendo.mp3?rlkey=fsfaoncluzc91r7ztbyqx40hf&st=mnc738l1&raw=1',
    },
    {
      'title': 'Big Blue',
      'url':
          'https://www.dropbox.com/scl/fi/7e3nsr472ru1un3kmrxrk/360ytmp3.com_192kbps-f-zero-big-blue-super-nintendo.mp3?rlkey=em754chjz9zi3wzggt8w53dvd&st=jdmc8lyc&raw=1',
    },
    {
      'title': 'Death Wind',
      'url':
          'https://www.dropbox.com/scl/fi/30gkoar6o4u10bxmut793/360ytmp3.com_192kbps-f-zero-death-wind-super-nintendo.mp3?rlkey=3ycf6s9wd8am55bn3nfibe908&st=eqwnwoko&raw=1',
    },
    {
      'title': 'Ending',
      'url':
          'https://www.dropbox.com/scl/fi/uw2grsz42f49tj17uxyep/360ytmp3.com_192kbps-f-zero-ending-super-nintendo.mp3?rlkey=n13j064734nkrxwf70g4j6axg&st=3wxdk1kn&raw=1',
    },
  ];

  // URL da imagem decorativa online
  final String imageUrl =
      'https://www.dropbox.com/scl/fi/0fjjvwuu3juruq6v0geea/F-Zero_capa-removebg-preview.png?rlkey=oavtnalvfvwdj7pn9peehwh5h&st=vaac95id&raw=1';

  @override
  void dispose() {
    _audioPlayer.dispose(); // Libera recursos quando o widget for destruído
    super.dispose();
  }

  // Função para tocar uma música específica
  Future<void> _playMusic(String url) async {
    if (isPlaying && currentMusicUrl == url) {
      // Pausa a música se estiver tocando
      await _audioPlayer.pause();
      setState(() {
        isPlaying = false;
      });
    } else {
      // Toca ou retoma a música
      await _audioPlayer.play(url);
      setState(() {
        isPlaying = true;
        currentMusicUrl = url;
      });
    }
  }

  // Função para parar a música
  Future<void> _stopMusic() async {
    await _audioPlayer.stop();
    setState(() {
      isPlaying = false;
      currentMusicUrl = '';
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Color.fromARGB(255, 134, 133, 129), // Cor do AppBar
        title: Text('Músicas'), // Título da tela
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.yellow), // Ícone de voltar
          onPressed: () {
            Navigator.pop(context); // Volta para a tela anterior
          },
        ),
      ),
      body: Container(
        // Fundo com gradiente
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [
              Color(0xFF2E003E),
              Color(0xFF8B2283)
            ], // Cores do gradiente
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
          ),
        ),
        child: Column(
          children: <Widget>[
            SizedBox(height: 20), // Espaçamento superior
            Text(
              'Trilha Sonora F-ZERO', // Título da trilha sonora
              style: TextStyle(
                fontSize: 24,
                color: Colors.white,
                fontWeight: FontWeight.bold,
              ),
            ),
            SizedBox(height: 20), // Espaçamento
            // Imagem decorativa
            Image.network(
              imageUrl,
              width: 210,
              height: 210,
              fit: BoxFit.cover,
            ),
            SizedBox(height: 50), // Espaçamento abaixo da imagem

            // Lista de músicas com botões de tocar/pausar
            Expanded(
              child: ListView.builder(
                itemCount: musicList.length, // Número de músicas
                itemBuilder: (context, index) {
                  String title = musicList[index]['title']!; // Título da música
                  String url = musicList[index]['url']!; // URL da música
                  return Column(
                    children: [
                      Text(
                        title, // Nome da música
                        style: TextStyle(
                          fontSize: 18,
                          color: Colors.white,
                        ),
                      ),
                      IconButton(
                        icon: Icon(
                          isPlaying && currentMusicUrl == url
                              ? Icons
                                  .pause // Ícone de pausa se a música estiver tocando
                              : Icons
                                  .play_arrow, // Ícone de play se não estiver tocando
                          color: Colors.white,
                        ),
                        onPressed: () {
                          _playMusic(
                              url); // Toca ou pausa a música ao pressionar
                        },
                      ),
                      SizedBox(height: 10), // Espaçamento entre as músicas
                    ],
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}

```

# Tela Personagens
```Dart
import 'package:flutter/material.dart';

class Personagem extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Personagens'),
        backgroundColor: Color.fromARGB(255, 134, 133, 129), // Cor da AppBar
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.yellow),
          onPressed: () {
            Navigator.pop(context); // Volta à tela anterior
          },
        ),
      ),
      body: SingleChildScrollView(
        child: Container(
          width: MediaQuery.of(context).size.width,
          decoration: BoxDecoration(
            gradient: LinearGradient(
              colors: [Color(0xFF2E003E), Color(0xFF8B2283)],
              begin: Alignment.topCenter,
              end: Alignment.bottomCenter,
            ),
          ),
          child: Column(
            children: <Widget>[
              SizedBox(height: 20),
              
              // Personagem 1: Captain Falcon
              PersonagemWidget(
                nome: 'CAPTAIN FALCON',
                nave: 'BLUE FALCON',
                imagemNave:
                    'https://www.dropbox.com/scl/fi/epkg66dsnn6j4s1sfhifb/Blue_FalconSNES2-removebg-preview.png?rlkey=r14pujrdd9k4tb4vqzluz8eti&st=2jg4txm7&raw=1',
                imagemPersonagem:
                    'https://www.dropbox.com/scl/fi/4d63if8cw69uewfce84ep/captain_falcon.png?rlkey=97x9eql2obks6crfxkjl5ge7a&st=m60drw31&raw=1',
                descricaoPersonagem:
                    'O lendário piloto de F-Zero, conhecido tanto por suas habilidades excepcionais nas pistas quanto por seu misterioso passado. Captain Falcon é famoso por seu estilo de pilotagem agressivo e sua nave lendária, a Blue Falcon.',
                descricaoNave:
                    'A Blue Falcon é a nave de alta performance pilotada por Captain Falcon. Equipada com um excelente equilíbrio entre velocidade e manobrabilidade, ela é uma das naves mais confiáveis em qualquer circuito, tornando-a ideal tanto para iniciantes quanto para pilotos experientes.',
                corNome: Colors.blueAccent,
                corNave: Colors.blue,
                fonteNome: TextStyle(
                    fontFamily: 'Roboto',
                    fontSize: 30,
                    fontWeight: FontWeight.bold),
                fonteNave: TextStyle(fontFamily: 'Arial', fontSize: 25),
                corPersonagem: Colors.blue.withOpacity(0.2),
                corCaixaNave: Colors.blueAccent.withOpacity(0.3),
              ),
              SizedBox(height: 20),

              // Personagem 2: Dr. Stewart
              PersonagemWidget(
                nome: 'DR. STEWART',
                nave: 'GOLDEN FOX',
                imagemNave:
                    'https://www.dropbox.com/scl/fi/hy1jioluzab13qz4xwjmp/Golden_FoxSNES2-removebg-preview.png?rlkey=riqpndafp1460rf1eqthkfzkl&st=yzxmamrf&raw=1',
                imagemPersonagem:
                    'https://www.dropbox.com/scl/fi/bf5tbbub049y2e0rmn43y/Dr._StewartSNES2-removebg-preview.png?rlkey=7g5znksji25febofqhxqp2wt8&st=jnfkxox5&raw=1',
                descricaoPersonagem:
                    'Dr. Stewart é um médico brilhante e engenheiro especializado em tecnologia de naves. Após a morte de seu pai, ele herdou a Golden Fox, uma das naves mais rápidas de F-Zero. Além de suas habilidades médicas, Dr. Stewart é um piloto extremamente habilidoso, conhecido por sua precisão nas manobras.',
                descricaoNave:
                    'A Golden Fox é famosa por sua incrível aceleração, o que permite a Stewart sair na frente de seus competidores rapidamente. No entanto, sua baixa durabilidade exige que o piloto tenha extrema precisão e cuidado, já que a nave não aguenta muitos impactos.',
                corNome: Colors.yellow,
                corNave: Colors.orangeAccent,
                fonteNome: TextStyle(
                    fontFamily: 'Georgia',
                    fontSize: 28,
                    fontWeight: FontWeight.bold),
                fonteNave: TextStyle(fontFamily: 'Courier', fontSize: 24),
                corPersonagem: Colors.yellow.withOpacity(0.2),
                corCaixaNave: Colors.orangeAccent.withOpacity(0.3),
              ),
              SizedBox(height: 20),

              // Personagem 3: Pico
              PersonagemWidget(
                nome: 'PICO',
                nave: 'WILD GOOSE',
                imagemNave:
                    'https://www.dropbox.com/scl/fi/mdqefxnkecq4aackpn1qs/Wild_GooseSNES-removebg-preview.png?rlkey=15k4gydq8trdxb5ao8fs5sz9v&st=0evgtjdk&raw=1',
                imagemPersonagem:
                    'https://www.dropbox.com/scl/fi/yka6ke3f5sknfq1v5ako9/PicoSNES2.PNG-removebg-preview.png?rlkey=u9nn9sj7wicpyf130gmkrowwv&st=ftguhg7z&raw=1',
                descricaoPersonagem:
                    'Pico é um alienígena ex-militar temido por sua agressividade e comportamento imprevisível. Antes de se tornar um piloto de F-Zero, ele era um soldado altamente treinado, com habilidades em combate que o tornam uma ameaça dentro e fora das pistas. Sua nave, Wild Goose, reflete sua personalidade implacável.',
                descricaoNave:
                    'A Wild Goose é uma nave extremamente resistente, capaz de suportar grandes danos. Ela não é a mais rápida, mas sua durabilidade compensa qualquer desvantagem em velocidade, permitindo que Pico use táticas mais agressivas para eliminar seus oponentes.',
                corNome: Colors.green,
                corNave: Colors.purple,
                fonteNome: TextStyle(
                    fontFamily: 'Verdana',
                    fontSize: 30,
                    fontWeight: FontWeight.bold),
                fonteNave: TextStyle(fontFamily: 'Times', fontSize: 25),
                corPersonagem: Colors.green.withOpacity(0.2),
                corCaixaNave: Colors.purple.withOpacity(0.3),
              ),
              SizedBox(height: 20),

              // Personagem 4: Samurai Goroh
              PersonagemWidget(
                nome: 'SAMURAI GOROH',
                nave: 'FIRE STINGRAY',
                imagemNave:
                    'https://www.dropbox.com/scl/fi/3oudo9b8qj9rdqgd88mr6/Fire_StingraySNES2-removebg-preview.png?rlkey=duim2vl2qhak37viihgslonpc&st=bad46tgj&raw=1',
                imagemPersonagem:
                    'https://www.dropbox.com/scl/fi/6bo9jgw1kmjl3yh8ukshs/Samurai_GorohSNES.PNG-removebg-preview.png?rlkey=retiubgyz7q1sow1peg9l1dfu&st=lz73tf1s&raw=1 ',
                descricaoPersonagem:
                    'Samurai Goroh é o arquirrival de Captain Falcon e líder de uma gangue de mercenários. Embora seja conhecido por suas táticas sujas e traições, ele é um piloto habilidoso que usa sua força e astúcia para dominar nas corridas.',
                descricaoNave:
                    'A Fire Stingray é uma das naves mais rápidas em termos de velocidade máxima, mas sua aceleração é bastante lenta. Seu design robusto permite que Goroh suporte colisões enquanto espera o momento certo para alcançar seus oponentes e ultrapassá-los nas retas longas.',
                corNome: Colors.red,
                corNave: Colors.pinkAccent,
                fonteNome: TextStyle(
                    fontFamily: 'Futura',
                    fontSize: 28,
                    fontWeight: FontWeight.bold),
                fonteNave: TextStyle(fontFamily: 'Helvetica', fontSize: 24),
                corPersonagem: Colors.red.withOpacity(0.2),
                corCaixaNave: Colors.pinkAccent.withOpacity(0.3),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// Widget personalizado para o Personagem
class PersonagemWidget extends StatelessWidget {
  final String nome;
  final String nave;
  final String imagemNave;
  final String imagemPersonagem;
  final String descricaoPersonagem;
  final String descricaoNave;
  final Color corNome;
  final Color corNave;
  final TextStyle fonteNome;
  final TextStyle fonteNave;
  final Color corPersonagem;
  final Color corCaixaNave;

  PersonagemWidget({
    required this.nome,
    required this.nave,
    required this.imagemNave,
    required this.imagemPersonagem,
    required this.descricaoPersonagem,
    required this.descricaoNave,
    required this.corNome,
    required this.corNave,
    required this.fonteNome,
    required this.fonteNave,
    required this.corPersonagem,
    required this.corCaixaNave,
  });

  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        // Caixa da nave
        Container(
          color: corCaixaNave,
          padding: EdgeInsets.all(10),
          child: Column(
            children: [
              Text(
                nave,
                style: fonteNave.copyWith(color: corNave),
              ),
              Image.network(imagemNave,
                  width: 300, height: 290), // Imagem da nave
              Padding(
                padding: const EdgeInsets.all(8.0),
                child: Text(
                  descricaoNave,
                  style: TextStyle(color: Colors.white),
                  textAlign: TextAlign.start,
                ),
              ),
            ],
          ),
        ),
        // Caixa do personagem
        Container(
          color: corPersonagem,
          padding: EdgeInsets.all(10),
          child: Column(
            children: [
              Image.network(imagemPersonagem,
                  width: 550, height: 350), // Imagem do personagem
              Text(
                nome,
                style: fonteNome.copyWith(color: corNome),
              ),
              Container(
                child: Text(
                  descricaoPersonagem,
                  style: TextStyle(color: Colors.white),
                  textAlign: TextAlign.center,
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }
}

```
