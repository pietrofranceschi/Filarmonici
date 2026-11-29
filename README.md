# I Filarmonici di Trento – sito web

Repository ufficiale del sito dell'Orchestra **"I Filarmonici" di Trento**:

👉 **https://www.filarmonicitrento.it**

Il sito raccoglie i concerti in programma, l'archivio di tutti i concerti dal 1996 a oggi
(programmi, locandine, programmi di sala, articoli, video), l'organico, il curriculum e le
collaborazioni dell'orchestra.

## Come è fatto

Il sito è statico, generato con [Hugo](https://gohugo.io/) senza temi esterni: tutti i layout
sono in `layouts/`.

| Percorso | Contenuto |
|---|---|
| `content/<anno>/` | Una pagina per concerto (Markdown, front matter TOML) |
| `content/service/InEvidenza.md` | Concerto "in evidenza" in homepage |
| `content/timeline/` | Timeline dei concerti, generata in automatico dalle pagine per anno |
| `content/organico/`, `curriculum/`, `collaborazioni/`, `media/`, `contatti/` | Pagine del menu |
| `static/images/` | Locandine, programmi di sala e foto (versioni ridotte per il web) |
| `layouts/` | Template HTML e partial |
| `config.toml` | Configurazione del sito e del menu |
| `docs/` | Sito compilato, quello che viene pubblicato |

## Aggiornare il sito

```bash
hugo server   # anteprima locale su http://localhost:1313
hugo          # compila il sito in docs/
git commit -am "Descrizione della modifica"
git push
```

La cartella `docs/` va committata insieme ai contenuti. Il server scarica l'ultima versione da
GitHub due volte al giorno (alle 7:00 e alle 19:00), quindi le modifiche compaiono online
entro qualche ora dal push.

### Nuovo concerto

1. Creare `content/<anno>/<nome>.md` partendo da una pagina esistente; `date` (formato
   `AAAA-MM-GG`) è la data reale del concerto e determina la posizione nella Timeline
2. Mettere la locandina ridotta in `static/images/` e richiamarla con
   `{{< figure src="/images/nome_file.jpg" width="500px" >}}`
3. Se è il prossimo concerto, aggiornare `content/service/InEvidenza.md`
4. `hugo`, controllare con `hugo server`, poi commit e push

L'area riservata ai musicisti (parti e spartiti) non fa parte di questo repository.

## Contatti

- Email: filarmonicitrento[at]gmail.com
- [Facebook](https://www.facebook.com/filarmonicitrento/)
- [Instagram](https://www.instagram.com/orchestra_filarmoniciditrento)
