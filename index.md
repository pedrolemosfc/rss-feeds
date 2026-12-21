# RSS feeds index

Generated: 2026-12-21 06:02 UTC

## Native feeds (not scraped)

- **Piauí**: https://piaui.uol.com.br/feed/ — native
- **TIME**: https://time.com/feed/ — native (one feed covers all sections)
- **ISMO**: https://www.ismo.mov/rss/ — native Ghost main (covers sections)
- **Ugly Things**: https://ugly-things.com/feed/ — native
- **Panenka**: https://www.panenka.org/feed/ — native (main covers all sections)
- **Folha Ilustrada**: https://feeds.folha.uol.com.br/ilustrada/rss091.xml — native approximate for jazz/críticas/show topics
- **Guia Folha site-wide**: https://guia.folha.uol.com.br/rss.xml — native site-wide
- **Estadão Cultura**: https://www.estadao.com.br/arc/outboundfeeds/feeds/rss/sections/cultura/?body=%7B%22layout%22:%22google-news%22%7D — native section feed (not author-specific)
- **Veja SP site-wide**: https://vejasp.abril.com.br/feed/ — native site-wide (not column)
- **Correio site-wide**: https://www.correiobraziliense.com.br/feed/ — native site-wide (not author)
- **Anthropic News (RSSHub)**: https://rsshub.bestblogs.dev/anthropic/news — closest to Claude via RSSHub, unofficial

## Scraped feeds

- **folha-jazz** [OK] items=82 → `out/folha-jazz.xml`  source: https://www1.folha.uol.com.br/folha-topicos/jazz/  
  notes: scraped 82 items
- **folha-criticas-de-musica** [OK] items=48 → `out/folha-criticas-de-musica.xml`  source: https://www1.folha.uol.com.br/folha-topicos/criticas-de-musica/  
  notes: scraped 48 items
- **folha-show** [OK] items=47 → `out/folha-show.xml`  source: https://www1.folha.uol.com.br/folha-topicos/show/  
  notes: scraped 47 items
- **guia-restaurantes** [OK] items=88 → `out/guia-restaurantes.xml`  source: https://guia.folha.uol.com.br/restaurantes/  
  notes: scraped 88 items
- **guia-shows** [OK] items=90 → `out/guia-shows.xml`  source: https://guia.folha.uol.com.br/shows/  
  notes: scraped 90 items
- **estadao-sergio-martins** [OK] items=5 → `out/estadao-sergio-martins.xml`  source: https://www.estadao.com.br/cultura/sergio-martins/  
  notes: scraped 5 items
- **vejasp-tudo-de-som** [OK] items=30 → `out/vejasp-tudo-de-som.xml`  source: https://vejasp.abril.com.br/coluna/tudo-de-som/  
  notes: scraped 30 items
- **correio-irlam-rocha-lima** [OK] items=10 → `out/correio-irlam-rocha-lima.xml`  source: https://www.correiobraziliense.com.br/autor/irlam-rocha-lima/page/1/  
  notes: scraped 10 items
- **billboard-br-sergio-martins** [FAIL] items=0 → `out/billboard-br-sergio-martins.xml`  source: https://billboard.com.br/author/sergio-martins/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **asil-insights** [FAIL] items=0 → `out/asil-insights.xml`  source: https://asil.org/insights/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **xai-news** [OK] items=37 → `out/xai-news.xml`  source: https://x.ai/news  
  notes: scraped 37 items
- **claude-blog** [FAIL] items=0 → `out/claude-blog.xml`  source: https://claude.com/blog  
  notes: no article items found (empty or unparseable HTML)
- **espaco-unimed-agenda** [FAIL] items=0 → `out/espaco-unimed-agenda.xml`  source: https://www.espacounimed.com.br/agenda-de-shows/  
  notes: fetch failed: URLError: <urlopen error [Errno 101] Network is unreachable>
- **page9-artes** [OK] items=20 → `out/page9-artes.xml`  source: https://page9.com/artes  
  notes: scraped 20 items
- **musicalidade** [OK] items=100 → `out/musicalidade.xml`  source: https://musicalidade.com/  
  notes: scraped 100 items
- **qobuz-magazine-br** [OK] items=62 → `out/qobuz-magazine-br.xml`  source: https://www.qobuz.com/br-pt/magazine  
  notes: scraped 62 items
- **noize** [OK] items=100 → `out/noize.xml`  source: https://www.noize.com.br/  
  notes: scraped 100 items
- **treblezine** [FAIL] items=0 → `out/treblezine.xml`  source: https://www.treblezine.com/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **estado-da-arte** [OK] items=100 → `out/estado-da-arte.xml`  source: https://estadodaarte.estadao.com.br/  
  notes: scraped 100 items
- **aida-noticias-do-dia** [FAIL] items=0 → `feeds/aida-noticias-do-dia.xml`  source: https://aida.org.br/category/noticias-do-dia/feed/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **recall-changelog** [OK] items=10 → `feeds/recall-changelog.xml`  source: https://feedback.recall.it/api/changelog/feed.rss  
  notes: mirrored 10 native items
- **ens-acontece** [FAIL] items=0 → `feeds/ens-acontece.xml`  source: https://acontece.ens.edu.br/feed/  
  notes: fetch failed: URLError: <urlopen error timed out>
- **kmm-blog** [FAIL] items=0 → `feeds/kmm-blog.xml`  source: https://kmm.com.br/feed/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **nubank-parque-shows** [OK] items=10 → `feeds/nubank-parque-shows.xml`  source: https://nubankparque.com/category/agenda/shows/feed/  
  notes: mirrored 10 native items
- **terra-sp** [FAIL] items=0 → `feeds/terra-sp.xml`  source: https://terrasp.com/feed/  
  notes: fetch failed: URLError: <urlopen error [Errno 101] Network is unreachable>
- **mis-sp** [OK] items=21 → `feeds/mis-sp.xml`  source: https://mis-sp.org.br/eventos/feed/  
  notes: mirrored 21 native items
- **teatro-b32** [OK] items=1 → `feeds/teatro-b32.xml`  source: https://teatrob32.com.br/feed/  
  notes: mirrored 1 native items
- **tokio-marine-hall** [OK] items=10 → `feeds/tokio-marine-hall.xml`  source: https://www.tokiomarinehall.com.br/feed/  
  notes: mirrored 10 native items
- **casa-natura-musical** [OK] items=10 → `feeds/casa-natura-musical.xml`  source: https://casanaturamusical.com.br/eventos/feed/  
  notes: mirrored 10 native items
- **guarulhos-cultural** [OK] items=10 → `feeds/guarulhos-cultural.xml`  source: https://guarulhoscultural.com.br/feed/  
  notes: mirrored 10 native items
- **concerto** [OK] items=10 → `feeds/concerto.xml`  source: https://concerto.com.br/rss.xml  
  notes: mirrored 10 native items
- **abti** [OK] items=10 → `feeds/abti.xml`  source: https://www.abti.org.br/feed/  
  notes: mirrored 10 native items
- **buonny-blog** [FAIL] items=0 → `feeds/buonny-blog.xml`  source: https://buonny.com.br/feed/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **tecnologistica** [FAIL] items=0 → `feeds/tecnologistica.xml`  source: https://www.tecnologistica.com.br/noticias/  
  notes: fetch failed: URLError: <urlopen error timed out>
- **teatro-bradesco** [OK] items=34 → `feeds/teatro-bradesco.xml`  source: https://sites.opusentretenimento.com/api/tbsp/events  
  notes: scraped 34 events
- **vibra-sp** [FAIL] items=0 → `feeds/vibra-sp.xml`  source: https://sites.opusentretenimento.com/api/vibra/events  
  notes: no event items found
- **theatro-municipal** [FAIL] items=0 → `feeds/theatro-municipal.xml`  source: https://theatromunicipal.org.br/programacao/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **multi-arena-campinas** [FAIL] items=0 → `feeds/multi-arena-campinas.xml`  source: https://multiarenacampinas.com.br/programacao/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **suhai-music-hall** [FAIL] items=0 → `feeds/suhai-music-hall.xml`  source: https://suhaimusichall.com.br/eventos/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **blue-note-sp** [OK] items=50 → `feeds/blue-note-sp.xml`  source: https://bluenotesp.com/shows/  
  notes: scraped 50 events
- **arena-b3** [OK] items=2 → `feeds/arena-b3.xml`  source: https://site.bileto.sympla.com.br/arenab3/  
  notes: scraped 2 events
- **bourbon-street** [OK] items=18 → `feeds/bourbon-street.xml`  source: https://site.bileto.sympla.com.br/bourbonstreet/  
  notes: scraped 18 events
- **songkick-pacaembu** [OK] items=6 → `feeds/songkick-pacaembu.xml`  source: https://www.songkick.com/venues/494316-mercado-livre-arena-pacaembu  
  notes: scraped 6 events
- **fabrique-club** [FAIL] items=0 → `feeds/fabrique-club.xml`  source: https://www.bandsintown.com/pt/v/10077222-fabrique-club  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **morumbis-live-nation** [OK] items=9 → `feeds/morumbis-live-nation.xml`  source: https://www.livenation.com.br/est%C3%A1dio-morumbis-tickets-vdp1277377  
  notes: scraped 9 events
- **carioca-club** [OK] items=16 → `feeds/carioca-club.xml`  source: https://www.clubedoingresso.com/cariocaclub  
  notes: scraped 16 events
- **juventus-eventos** [OK] items=12 → `feeds/juventus-eventos.xml`  source: https://www.juventus.com.br/eventos/  
  notes: scraped 12 events
- **komplexo-tempo** [FAIL] items=0 → `feeds/komplexo-tempo.xml`  source: https://komplexotempo.com.br/agenda-de-eventos/  
  notes: fetch failed: URLError: <urlopen error [Errno 101] Network is unreachable>
- **btg-pactual-hall** [OK] items=10 → `feeds/btg-pactual-hall.xml`  source: https://btgpactualhall.com.br/programacao/  
  notes: scraped 10 events
- **sala-sao-paulo** [OK] items=40 → `feeds/sala-sao-paulo.xml`  source: https://salasaopaulo.art.br/salasp/pt/programacao-ingressos  
  notes: scraped 40 events
- **audio-sp** [OK] items=29 → `feeds/audio-sp.xml`  source: https://audiosp.com.br/programacao  
  notes: scraped 29 events
- **teatro-das-artes-sp** [OK] items=7 → `feeds/teatro-das-artes-sp.xml`  source: https://teatrodasartessp.com.br/programacao/  
  notes: scraped 7 events
- **casa-de-francisca** [OK] items=28 → `feeds/casa-de-francisca.xml`  source: https://casadefrancisca.art.br/novo/programacao  
  notes: scraped 28 events
- **jazz-b** [OK] items=8 → `feeds/jazz-b.xml`  source: https://www.jazzb.com.br/shows  
  notes: scraped 8 events
- **cavern-club-sp** [OK] items=7 → `feeds/cavern-club-sp.xml`  source: https://thecavernclubsp.com.br/agenda/  
  notes: scraped 7 events
- **manifesto-bar** [OK] items=9 → `feeds/manifesto-bar.xml`  source: https://manifestobar.com.br/bar/programacao/  
  notes: scraped 9 events
- **multiplan-hall-sc** [FAIL] items=0 → `feeds/multiplan-hall-sc.xml`  source: https://www.ticketmaster.com.br/venue/multiplan-hall-sc  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **rockambole-meaple** [OK] items=4 → `feeds/rockambole-meaple.xml`  source: https://meaple.com.br/rockambole  
  notes: scraped 4 events
- **itau-cultural-agenda** [OK] items=50 → `feeds/itau-cultural-agenda.xml`  source: https://www.itaucultural.org.br/agenda  
  notes: scraped 50 events
- **cine-joia** [OK] items=50 → `feeds/cine-joia.xml`  source: https://www.cinejoia.com.br/agenda/  
  notes: scraped 50 events
- **porta-shotgun** [FAIL] items=0 → `feeds/porta-shotgun.xml`  source: https://shotgun.live/pt-br/venues/p-o-r-t-a  
  notes: fetch failed: HTTPError: HTTP Error 429: Too Many Requests
- **cultura-artistica** [FAIL] items=0 → `feeds/cultura-artistica.xml`  source: https://culturaartistica.org/eventos/  
  notes: fetch failed: HTTPError: HTTP Error 403: Forbidden
- **bona-casa-musica** [FAIL] items=0 → `feeds/bona-casa-musica.xml`  source: https://www.eventim.com.br/artist/bona-casa-musica/  
  notes: fetch failed: TimeoutError: The read operation timed out
- **farol-conde-arena** [FAIL] items=0 → `feeds/farol-conde-arena.xml`  source: https://farmacondearena.com.br/agenda  
  notes: no event items found
- **tldb-livesets** [FAIL] items=0 → `feeds/tldb-livesets.xml`  source: https://tldb.co/  
  notes: fetch failed: URLError: <urlopen error timed out>
- **bona-eventim-venue** [FAIL] items=0 → `feeds/bona-eventim-venue.xml`  source: https://www.eventim.com.br/city/sao-paulo-943/venue/bona-89347/  
  notes: fetch failed: TimeoutError: The read operation timed out
- **cafe-brasil-premium** [OK] items=80 → `feeds/cafe-brasil-premium.xml`  source: https://www.cafebrasilpremium.com.br/app  
  notes: scraped 80 events
- **cabinet-magazine** [OK] items=80 → `feeds/cabinet-magazine.xml`  source: https://www.cabinetmagazine.org/  
  notes: scraped 80 events
- **arena-sertaneja-fever** [OK] items=5 → `feeds/arena-sertaneja-fever.xml`  source: https://feverup.com/pt/sao-paulo/venue/arena-sertaneja  
  notes: scraped 5 events
- **heptabase-changelog** [OK] items=80 → `feeds/heptabase-changelog.xml`  source: https://wiki.heptabase.com/changelog  
  notes: scraped 80 events
- **fabric-changelog** [OK] items=3 → `feeds/fabric-changelog.xml`  source: https://fabric.so/info/changelog  
  notes: scraped 3 events
- **tradexa-blog** [OK] items=20 → `feeds/tradexa-blog.xml`  source: https://www.tradexa.com.br/blog  
  notes: scraped 20 events
- **cnseg-noticias** [FAIL] items=0 → `feeds/cnseg-noticias.xml`  source: https://cnseg.org.br/noticias  
  notes: no event items found
- **colossus** [OK] items=80 → `feeds/colossus.xml`  source: https://colossus.com/  
  notes: scraped 80 events
- **antt-ementario** [OK] items=50 → `feeds/antt-ementario.xml`  source: https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirEmentarioANTT&cod_modulo=623&cod_menu=9230  
  notes: scraped 50 events
- **antt-cargas-rodoviarias** [OK] items=2 → `feeds/antt-cargas-rodoviarias.xml`  source: https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirEmentarioANTT&cod_modulo=623&cod_menu=9230  
  notes: scraped 2 events
- **antt-noticias** [FAIL] items=0 → `feeds/antt-noticias.xml`  source: https://www.gov.br/antt/pt-br/assuntos/noticias-defeso-eleitoral  
  notes: fetch failed: URLError: <urlopen error [Errno 101] Network is unreachable>
- **sest-senat** [FAIL] items=0 → `feeds/sest-senat.xml`  source: https://www.sestsenat.org.br/noticias  
  notes: no event items found
- **cly-blog** [OK] items=50 → `feeds/cly-blog.xml`  source: https://cly-blog.blogspot.com/  
  notes: scraped 50 events
- **itl-noticias** [OK] items=50 → `feeds/itl-noticias.xml`  source: https://itl.org.br/noticias/  
  notes: scraped 50 events
- **cnt-noticias** [FAIL] items=0 → `feeds/cnt-noticias.xml`  source: https://www.cnt.org.br/  
  notes: no event items found
- **cnt-pesquisas** [FAIL] items=0 → `feeds/cnt-pesquisas.xml`  source: https://www.cnt.org.br/pesquisas  
  notes: no event items found
- **cafe-com-tony** [FAIL] items=0 → `feeds/cafe-com-tony.xml`  source: https://www.youtube.com/@cafecomtony/videos  
  notes: no event items found
- **instituto-care-programacao** [FAIL] items=0 → `feeds/instituto-care-programacao.xml`  source: https://institutocare.org.br/programacao/  
  notes: no event items found
- **hangar-110** [OK] items=8 → `feeds/hangar-110.xml`  source: https://www.hangar110.com.br/agenda/  
  notes: scraped 8 events

## Combined feeds

- **folha-musica-topicos** [OK] items=176 → `out/folha-musica-topicos.xml`  
  notes: merged 3 feeds -> 176 unique items (from ['folha-jazz', 'folha-criticas-de-musica', 'folha-show'])
- **guia-folha-restaurantes-shows** [OK] items=178 → `out/guia-folha-restaurantes-shows.xml`  
  notes: merged 2 feeds -> 178 unique items (from ['guia-restaurantes', 'guia-shows'])
