# Política de seleção — agente de varredura (valedoig.com.br)

Autorizada pelo dono do projeto em 11/11/2026. Vale para as publicações **autônomas** do agente.
Matérias enviadas pelo usuário seguem o fluxo com "ok" explícito (ver `CLAUDE.md`).

## Cotas
- **Grade autônoma: 07h, 10h, 14h, 16h, 19h e 21h** (uma matéria por horário, 6 por dia). Horários 12h e 17h são do usuário.
- Varreduras: ~06h30 (alimenta 07h, 10h e 14h) e ~13h30 (alimenta 14h, 16h, 19h e 21h), horário de Brasília.
- Se uma varredura não achar nada que cumpra os critérios, não completa a cota. Não forçar matéria fraca.
- Horário: próximo horário livre da grade autônoma (07h, 10h, 14h, 16h, 19h, 21h). Nunca usar 12h ou 17h.

## Prioridade de fontes (em ordem)
1. **Emergência e risco à população:** Defesa Civil (alerta de chuva, enchente, rio, deslizamento), Corpo de Bombeiros, interdições de rodovias, queda de energia ou água em grande escala.
2. **Previsão do tempo** para a região (União da Vitória, Porto União, Paulo Frontin, Paula Freitas, Bituruna, Cruz Machado, General Carneiro, São Mateus do Sul).
3. **Prefeituras** da região: União da Vitória, Porto União, Bituruna, Cruz Machado, São Mateus do Sul, Paula Freitas, General Carneiro, Paulo Frontin.
4. **Câmaras de vereadores:** União da Vitória, Porto União (sessões, votações, projetos de lei com efeito na população).
5. **Polícia** (PM, PC, PRF): ocorrências de interesse público, operações, alertas e orientações. Ocorrências menores sem interesse público não entram.
6. **Outros:** UGV, Unespar, UB Play TV, Portal da Cidade, Detran-PR, Sanepar, Copel, Assembleia Legislativa — só se tiver utilidade clara para o leitor local.

## Fontes indicadas pelo dono (14/11/2026)
Varrer estas fontes além da prioridade acima. Perfis do Instagram via business_discovery (Graph API); sites via leitura direta.
- **Sites:** https://www.simepar.br/ (clima) · https://www.policiacivil.pr.gov.br/ (Polícia Civil)
- **Câmaras:** @camaradeuniaodavitoria · @camarapu
- **Portais e mídia:** @portaldacidadeuniaodavitoria · @ubplaytv
- **Prefeituras:** @prefeituracruzmachado · @prefeiturasms · @prefeitura.paulafreitas · @prefgeneralcarneiro · @prefeitura_bituruna · @prefpaulofrontin
- **Universidades:** @ugv.edu.br · @unesparuvoficial
- **Perfil pessoal:** @julianohassan76 — é conta pessoal, a API não lê. Usar só se o conteúdo chegar por outra fonte com texto completo.

## Critérios para publicar (todos obrigatórios)
- Notícia nova (publicada nas últimas 24 h na fonte) e ainda não publicada no portal. Checar antes com `verificar.js "<trecho do título>"` e na home.
- Utilidade ou interesse público para a região.
- Dados verificáveis em fonte oficial ou em veículo conhecido. Se a informação depender só de uma legenda curta, procurar a fonte completa antes ou não publicar.
- Texto próprio, fiel aos dados e às citações. Nunca copiar trechos longos.

## Não publicar (ou não sem decisão do usuário)
- Nome de vítima, testemunha, menor de idade ou suspeito antes de condenação. Usar "um homem de 35 anos", "uma mulher", etc.
- Conteúdo de cunho político-eleitoral durante período eleitoral, boatos, conteúdo sem fonte identificável.
- Conteúdo que expõe pessoa privada ou a intimidade de alguém.
- Matéria com dúvida sobre dados ou sobre se já foi publicada: vai para a fila do usuário em `agente/fila-usuario.md`.

## Formato obrigatório (mesmo das matérias com ok)
- Redação com texto próprio, fonte no campo `fonte` e último parágrafo "Com informações de/da <órgão ou veículo>."
- Foto: só usar se a fonte permitir ou tiver crédito. Sem autoria conhecida, crédito "Foto: Reprodução".
- **Foto do Instagram:** recortar só a foto da notícia, sem banner, logo, faixa, chapéu ou texto de outro veículo. A fonte fica no texto, não na imagem.
- Redes em toda matéria (site, WhatsApp, Instagram feed e storie, Facebook), pelos plugins do painel.
- Hashtag regional: `#ValeDoIguaçu` / `#valedoiguacu`.
- JSON em `materias/NN-slug.json`, resultado em `materias/NN-slug-resultado.json`. Commitar após publicar.

## Registro
Toda varredura registra em `agente/log-varredura.md`: data e hora, fontes consultadas, o que foi publicado (com número da matéria e horário), o que foi descartado e por quê.

## Limites conhecidos
- Fontes de clima e Defesa Civil (Simepar, INMET, Defesa Civil PR) podem não estar liberadas na rede do ambiente. Se bloquear, registrar no log e pedir liberação; não inventar previsão.
- Vídeos (reels) só têm a legenda como texto. Matéria só com legenda de vídeo é rasa: preferir fonte com texto.

## Fila e aprovação (decisão de 16/11/2026)
- Itens da `agente/fila-usuario.md` só são publicados depois de o usuário responder "ok N" (N = número do item) neste chat.
- Quando o "ok N" chegar, publicar na hora (`"agendamento": "agora"`), com o mesmo ensaio e registro de sempre, e marcar o item como publicado na fila.
- Rodadas agendadas não recebem respostas do chat. Elas só registram itens novos na fila e seguem o ciclo normal.
- Antes de publicar um item aprovado, reconfirmar que ele não foi publicado nem mudou (verificar.js e home).

## Foto (decisão de 16/11/2026)
- Preferir sempre matéria com foto utilizável (própria da fonte, com crédito; ou foto do Instagram recortada 16:9).
- Matéria sem foto: no máximo uma por dia, e nunca duas seguidas. Só entra se for de utilidade pública urgente e não houver foto utilizável; caso contrário, vai para a fila.
- Não existe imagem de reserva neste repositório. Não usar caminho de `valedoribeira`.

## Grade de rodadas (decisão de 16/11/2026)
- Varredura 06h30: alimenta 07h, 10h e 14h.
- Varredura 13h30: alimenta 14h, 16h, 19h e 21h.
- Varredura 18h30: prioriza 19h e 21h (quando ainda livres).

## Sites das fontes locais (testados em 16/11/2026)
Respondem e podem ser lidos pelas rodadas (quando a rede do ambiente estiver liberada):
- Prefeitura de Cruz Machado: https://www.cruzmachado.pr.gov.br/
- Prefeitura de São Mateus do Sul: https://www.saomateusdosul.pr.gov.br/
- Prefeitura de Bituruna: https://www.bituruna.pr.gov.br/
- Prefeitura de Porto União (SC): https://www.portouniao.sc.gov.br/ (responde 403; conferir depois)
- Defesa Civil PR: https://www.defesacivil.pr.gov.br/
- INMET (portal): https://portal.inmet.gov.br/

Pendentes (sem resposta nos testes; endereço a confirmar com o dono):
- Prefeituras: União da Vitória, Porto Vitória, Paula Freitas, Paulo Frontin
- Câmaras de vereadores: todas as cidades acima
- Entidades, escolas, hospitais e universidades: lista ainda não enviada
- INMET alertas (alertas2.inmet.gov.br) e Portal da Cidade (www.portaldacidadeuniaodavitoria.com.br)

## Capas e fotos para redes (decisão de 01/12/2026)
- Foto única ou de uma pessoa só: manter 16:9 (1280 × 720), com o rosto centralizado.
- Montagem com duas ou mais pessoas: menor e centralizada, com os rostos dentro da faixa central do storie (cerca de 405 px no meio do quadro 16:9). Sem fundo desfocado. Fundo liso escuro, sem degradê antigo.
- Tarja com a palavra-chave da matéria em caixa alta, em uma ou duas linhas, de forma que caiba na faixa do storie (sem cortar nas bordas).
- Antes de publicar uma capa, simular o recorte 9:16 e conferir que rostos e tarja aparecem inteiros.
