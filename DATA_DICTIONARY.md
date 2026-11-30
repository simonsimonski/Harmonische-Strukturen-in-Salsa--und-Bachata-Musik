# Datenwörterbuch

Dieses Dokument beschreibt die Variablen des im Rahmen der Bachelorarbeit
verwendeten Datensatzes salsa_bachata_corpus.csv. Der Datensatz umfasst 60 Songs aus den Genres Salsa
und Bachata.

## Variablenübersicht

| Variablenname | Beschreibung | Datentyp / Format |
|---|---|---|
| `song` | Titel des Songs | String |
| `artist` | Interpret bzw. Künstler | String |
| `playlist_count` | Anzahl der Playlists, in denen der Song erfasst wurde | Integer |
| `genre_salsa` | Genre: True = Salsa, False = Bachata  | Booelean |
| `year` | Erscheinungsjahr des Songs (Erstveröffentlichung) | Integer |
| `bpm` | Tempo des Songs in Beats per Minute | Numerisch |
| `key_val` | Song-Tonart | String |
| `duration` | Songdauer aus der verwendeten Datenquelle | Numerisch |
| `country` | Land der Veröffentlichung | String |
| `chords` | Manuell transkribierte Akkordfolge des Songs | Integer |
| `chord_count` | Anzahl der erfassten Akkorde | Integer |
| `duration_calc` | Für die Berechnungen verwendete Songdauer | Numerisch |
| `chords_per_minute` | Anzahl der Akkorde pro Minute | Numerisch |
| `chords_per_bar` | Anzahl der Akkorde pro Takt | Numerisch |

## Hinweise zur Datenstruktur

Die Variable `genre_salsa` dient der Unterscheidung zwischen den beiden
untersuchten Genres. Die genaue Codierung sowie die Einheiten und
Wertebereiche der einzelnen Variablen werden entsprechend ihrer Verwendung
im Jupyter-Notebook Harmonische_Strukturen_in_Salsa_und_Bachata_Musik.ipynb dokumentiert.
