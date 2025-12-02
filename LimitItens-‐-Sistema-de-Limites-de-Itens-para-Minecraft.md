<div style="font-family: Arial, sans-serif; color: #f9fafa; background:#151517; padding:20px; line-height:1.6;">

<h1>✨ Funcionalidades</h1>

<h2>🎯 Sistema de Limites Avançado</h2>
<ul>
  <li><strong>Limites Globais:</strong> Defina limites para qualquer item do Minecraft ou mods</li>
  <li><strong>Limites Pessoais:</strong> Adicione limites extras específicos por jogador</li>
  <li><strong>Limites por Grupo:</strong> Sistema de grupos com bônus configuráveis</li>
  <li><strong>Limite Total:</strong> Soma inteligente (global + pessoal + grupo)</li>
  <li><strong>Suporte Completo a Mods:</strong> Funciona com todos os itens de mods populares</li>
</ul>

<h2>👥 Sistema de Grupos</h2>
<ul>
  <li>Criação ilimitada de grupos personalizados</li>
  <li>Permissões específicas por grupo (ex: <code>limiteitens.vip</code>)</li>
  <li>Bônus de limite ajustável por grupo</li>
  <li>Gerenciamento fácil de membros</li>
  <li>Listagem completa de grupos e membros</li>
</ul>

<h2>🔧 Ferramentas Administrativas</h2>
<ul>
  <li><strong>Modo Bypass:</strong> Ative/desative limites temporariamente</li>
  <li><strong>Reset Seletivo:</strong> Remova blocos de jogadores específicos</li>
  <li><strong>Reset Global:</strong> Limpe todos os blocos colocados</li>
  <li><strong>Verificação Detalhada:</strong> Veja coordenadas exatas dos blocos</li>
  <li><strong>Recarga Instantânea:</strong> Recarregue configurações sem reiniciar</li>
</ul>

<h2>📊 Monitoramento e Controle</h2>
<ul>
  <li>Rastreamento preciso de cada bloco colocado</li>
  <li>Contagem automática de itens no inventário</li>
  <li>Logs persistentes em formato JSON</li>
  <li>Coordenadas X, Y, Z para fácil localização</li>
  <li>Histórico de colocação por jogador</li>
</ul>

<h2>🛡️ Prevenção de Abusos</h2>
<ul>
  <li>Bloqueio automático ao atingir limite</li>
  <li>Mensagens customizáveis de aviso</li>
  <li>Sistema de permissões robusto</li>
  <li>Proteção contra duplicação</li>
  <li>Compatível com outros mods de proteção</li>
</ul>

<h2>🔄 Persistência e Backup</h2>
<ul>
  <li>Salvamento automático em arquivos JSON</li>
  <li>Backup de dados dos jogadores</li>
  <li>Configurações facilmente editáveis</li>
  <li>Importação/exportação manual</li>
  <li>Recuperação em caso de falhas</li>
</ul>

<hr>

<h1>🎮 Comandos</h1>

<h2>📋 Comandos Principais</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Permissão</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">/limite ajudar</td>
    <td style="padding:8px;">Mostra todos os comandos</td>
    <td style="padding:8px;">op</td>
    <td style="padding:8px;">/limite ajudar</td>
  </tr>
  <tr>
    <td style="padding:8px;">/limite check</td>
    <td style="padding:8px;">Verifica limite do item na mão</td>
    <td style="padding:8px;">Não requer OP</td>
    <td style="padding:8px;">/limite check</td>
  </tr>
  <tr>
    <td style="padding:8px;">/limite list</td>
    <td style="padding:8px;">Lista todos os limites</td>
    <td style="padding:8px;">op</td>
    <td style="padding:8px;">/limite list</td>
  </tr>
  <tr>
    <td style="padding:8px;">/limite reload</td>
    <td style="padding:8px;">Recarrega configurações</td>
    <td style="padding:8px;">op</td>
    <td style="padding:8px;">/limite reload</td>
  </tr>
</table>

<hr>

<h2>⚙️ Definição de Limites</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Uso</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">setglobal</td>
    <td style="padding:8px;">Item na mão</td>
    <td style="padding:8px;">/limite setglobal &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setglobal 100</td>
  </tr>
  <tr>
    <td style="padding:8px;">setglobalitem</td>
    <td style="padding:8px;">Item específico</td>
    <td style="padding:8px;">/limite setglobalitem &lt;item&gt; &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setglobalitem minecraft:diamond 50</td>
  </tr>
  <tr>
    <td style="padding:8px;">setpersonal</td>
    <td style="padding:8px;">Limite pessoal</td>
    <td style="padding:8px;">/limite setpersonal &lt;player&gt; &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setpersonal Notch 20</td>
  </tr>
  <tr>
    <td style="padding:8px;">setpersonalitem</td>
    <td style="padding:8px;">Pessoal específico</td>
    <td style="padding:8px;">/limite setpersonalitem &lt;player&gt; &lt;item&gt; &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setpersonalitem Notch minecraft:diamond 30</td>
  </tr>
  <tr>
    <td style="padding:8px;">setall</td>
    <td style="padding:8px;">Todos os itens</td>
    <td style="padding:8px;">/limite setall &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setall 10</td>
  </tr>
  <tr>
    <td style="padding:8px;">setgroup</td>
    <td style="padding:8px;">Bônus do grupo</td>
    <td style="padding:8px;">/limite setgroup &lt;grupo&gt; &lt;quant&gt;</td>
    <td style="padding:8px;">/limite setgroup vip 30</td>
  </tr>
</table>

<hr>

<h2>🗑️ Remoção de Limites</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Uso</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">remove</td>
    <td style="padding:8px;">Item na mão</td>
    <td style="padding:8px;">/limite remove</td>
    <td style="padding:8px;">/limite remove</td>
  </tr>
  <tr>
    <td style="padding:8px;">removeglobalitem</td>
    <td style="padding:8px;">Item específico</td>
    <td style="padding:8px;">/limite removeglobalitem &lt;item&gt;</td>
    <td style="padding:8px;">/limite removeglobalitem minecraft:diamond</td>
  </tr>
  <tr>
    <td style="padding:8px;">removeall</td>
    <td style="padding:8px;">Todos limites</td>
    <td style="padding:8px;">/limite removeall</td>
    <td style="padding:8px;">/limite removeall</td>
  </tr>
</table>

<hr>

<h2>🔧 Gerenciamento de Blocos</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Uso</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">reset</td>
    <td style="padding:8px;">Blocos do jogador</td>
    <td style="padding:8px;">/limite reset &lt;player&gt;</td>
    <td style="padding:8px;">/limite reset Notch</td>
  </tr>
  <tr>
    <td style="padding:8px;">resetglobal</td>
    <td style="padding:8px;">Todos blocos</td>
    <td style="padding:8px;">/limite resetglobal</td>
    <td style="padding:8px;">/limite resetglobal</td>
  </tr>
</table>

<hr>

<h2>🚫 Sistema de Bypass</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Uso</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">bypass</td>
    <td style="padding:8px;">Para si mesmo</td>
    <td style="padding:8px;">/limite bypass &lt;on/off&gt;</td>
    <td style="padding:8px;">/limite bypass on</td>
  </tr>
  <tr>
    <td style="padding:8px;">bypassplayer</td>
    <td style="padding:8px;">Para outros</td>
    <td style="padding:8px;">/limite bypassplayer &lt;player&gt; &lt;on/off&gt;</td>
    <td style="padding:8px;">/limite bypassplayer Notch off</td>
  </tr>
</table>

<hr>

<h2>👥 Sistema de Grupos</h2>

<table style="width:100%; border-collapse: collapse; margin-top:10px;">
  <tr style="background:#222;">
    <th style="padding:8px;">Comando</th>
    <th style="padding:8px;">Descrição</th>
    <th style="padding:8px;">Uso</th>
    <th style="padding:8px;">Exemplo</th>
  </tr>
  <tr>
    <td style="padding:8px;">creategroup</td>
    <td style="padding:8px;">Cria grupo</td>
    <td style="padding:8px;">/limite creategroup &lt;nome&gt; &lt;perm&gt; &lt;bonus&gt;</td>
    <td style="padding:8px;">/limite creategroup vip limititens.vip 50</td>
  </tr>
  <tr>
    <td style="padding:8px;">addtogroup</td>
    <td style="padding:8px;">Adiciona jogador</td>
    <td style="padding:8px;">/limite addtogroup &lt;player&gt; &lt;grupo&gt;</td>
    <td style="padding:8px;">/limite addtogroup Notch vip</td>
  </tr>
  <tr>
    <td style="padding:8px;">removefromgroup</td>
    <td style="padding:8px;">Remove jogador</td>
    <td style="padding:8px;">/limite removefromgroup &lt;player&gt; &lt;grupo&gt;</td>
    <td style="padding:8px;">/limite removefromgroup Notch vip</td>
  </tr>
  <tr>
    <td style="padding:8px;">listgroups</td>
    <td style="padding:8px;">Lista grupos</td>
    <td style="padding:8px;">/limite listgroups</td>
    <td style="padding:8px;">/limite listgroups</td>
  </tr>
</table>

</div>
