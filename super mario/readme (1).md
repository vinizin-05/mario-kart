<h1>Desafio de projeto do Felipão: Mario Kart.JS</h1>

  <table>
        <tr>
            <td>
                <img src="./docs/img/images.jpg" alt="Mario Kart" width="200">
            </td>
            <td>
                <b>Objetivo:</b>
                <p>O objetivo da luta entre personagens de diferentes animes é determinar quem possui maior força, habilidade e inteligência em combate, colocando à prova seus poderes e estratégias. Além disso, a luta também busca mostrar o crescimento dos personagens, seus limites e sua capacidade de superação, servindo tanto como forma de competição quanto de entretenimento.</p>
            </td>
        </tr>
    </table>

<h2>Players</h2>
      <table style="border-collapse: collapse; width: 800px; margin: 0 auto;">
        <tr>
            <td style="border: 1px solid black; text-align: center;">
                <p>Luffy</p>
                <img src="./docs/img/219841.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 8</p>
                <p>Manobrabilidade: 10</p>
                <p>Poder: 8</p>
            </td>
             <td style="border: 1px solid black; text-align: center;">
                <p>toji</p>
                <img src="./docs/img/toji.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 10</p>
                <p>Manobrabilidade: 10</p>
                <p>Poder: 5</p>
            </td>
              <td style="border: 1px solid black; text-align: center;">
                <p>aizen</p>
                <img src="./docs/img/simo-aizen.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 10</p>
                <p>Manobrabilidade: 7</p>
                <p>Poder: 10</p>
            </td>
        </tr>
        <tr>
            <td style="border: 1px solid black; text-align: center;">
                <p>Goku</p>
                <img src="./docs/img/goku.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 10</p>
                <p>Manobrabilidade: 10</p>
                <p>Poder: 10</p>
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Tanjiro</p>
                <img src="./docs/img/tanjiro.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 7</p>
                <p>Manobrabilidade: 7</p>
                <p>Poder: 6</p>
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Madara</p>
                <img src="./docs/img/madar.gif" alt="Mario Kart" width="60" height="60">
            </td>
            <td style="border: 1px solid black; text-align: center;">
                <p>Velocidade: 10</p>
                <p>Manobrabilidade: 10</p>
                <p>Poder: 10</p>
            </td>
        </tr>
    </table>

<p></p>

<h3>🕹️ Regras & mecânicas:</h3>

<b>Jogadores:</b>

<input type="checkbox" id="jogadores-item" />
<label for="jogadores-item">O Computador deve receber dois personagens para disputar a corrida em um objeto cada</label>

<b>Pistas:</b>

<ul>
  <li><input type="checkbox" id="pistas-1-item" /> <label for="pistas-1-item">Os personagens irão correr em uma pista aleatória de 5 rodadas</label></li>
  <li><input type="checkbox" id="pistas-2-item" /> <label for="pistas-2-item">A cada rodada, será sorteado um bloco da pista que pode ser uma reta, curva ou confronto</label>
    <ul>
      <li><input type="checkbox" id="pistas-2-1-item" /> <label for="pistas-2-1-item">Caso o bloco da pista seja uma RETA, o jogador deve jogar um dado de 6 lados e somar o atributo VELOCIDADE, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-2-item" /> <label for="pistas-2-2-item">Caso o bloco da pista seja uma CURVA, o jogador deve jogar um dado de 6 lados e somar o atributo MANOBRABILIDADE, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Caso o bloco da pista seja um CONFRONTO, o jogador deve jogar um dado de 6 lados e somar o atributo PODER, quem perder, perde um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Nenhum jogador pode ter pontuação negativa (valores abaixo de 0)</label></li>
    </ul>
  </li>
</ul>

<b>Condição de vitória:</b>

<input type="checkbox" id="vitoria-item" />
<label for="vitoria-item">Ao final, vence quem acumulou mais pontos</label>
