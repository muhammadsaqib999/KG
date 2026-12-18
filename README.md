# 🎵 Music Knowledge Graph

A Knowledge-Based Systems (KBS) academic project that transforms Spotify Music Tracks datasets into an RDF/OWL-based Music Knowledge Graph using Python and RDFLib.

The project integrates music tracks, artists, albums, genres, and audio features into a unified semantic knowledge representation. It uses Semantic Web technologies, including RDF, OWL, and SPARQL, to establish meaningful relationships between music entities and enable intelligent data retrieval.

---

## 📌 1. Project Overview

Music metadata is often distributed across multiple datasets, making it difficult to explore relationships between tracks, artists, albums, genres, and audio characteristics.

This project addresses this problem by integrating multiple Spotify datasets into a single Music Knowledge Graph.

The graph represents information using RDF triples (Subject, Predicate, Object), allowing connected music information to be explored and retrieved through SPARQL queries.

## 🚀 2. Project Features

The project includes the following major components:

- **Ontology Creation:** Defines the knowledge structure using OWL classes, object properties, and datatype properties.
- **Knowledge Graph Construction:** Converts Spotify CSV datasets into RDF triples.
- **Semantic Relationships:** Connects tracks, artists, albums, genres, and audio feature profiles.
- **SPARQL Querying:** Retrieves information and explores relationships across connected music entities.
- **Graph Visualization:** Generates a visual representation of a sample Music Knowledge Graph.
- **Data Integration:** Combines multiple relational CSV datasets into one semantic knowledge base.

## 📊 3. Dataset

The project uses a curated popular-tracks subset of the public Spotify Tracks Dataset, filtered by popularity (popularity >= 55).

The dataset consists of four relational CSV files:

| Dataset | Description | Records |
|---|---|---:|
| tracks.csv | Track IDs, titles, album IDs, genres, popularity, duration, and explicit flag | 15,340 |
| artists.csv | Track-to-artist relationships | 22,111 |
| albums.csv | Album IDs and album names | 10,769 |
| audio_features.csv | Danceability, energy, loudness, acousticness, valence, tempo, and musical keys | 15,340 |

**Dataset Summary:**
- Total unique artists: 7,688
- Total genres: 110
- Total tracks: 15,340

## 📈 4. Knowledge Graph Statistics

The generated Music Knowledge Graph contains the following entities and relationships:

| Component | Total |
|---|---:|
| RDF Triples | 382,651 |
| Tracks | 15,340 |
| Artists | 7,688 |
| Albums | 10,769 |
| Audio Profiles | 15,340 |
| Genres | 110 |

These statistics represent the successfully generated knowledge graph.

## 🧠 5. Ontology Design

An OWL ontology was developed using RDFLib and saved as:

`output/music_ontology.owl`

The ontology contains 81 triples and defines the semantic structure of the Music Knowledge Graph.

### OWL Classes

Five main classes were defined:

| Class | Description |
|---|---|
| Track | Represents music tracks |
| Artist | Represents performing artists |
| Album | Represents music albums |
| Genre | Represents music genres |
| AudioProfile | Represents quantitative audio characteristics of a track |

### Object Properties

Object properties define relationships between different entities.

| Property | Domain | Range |
|---|---|---|
| performedBy | Track | Artist |
| performedTrack | Artist | Track |
| partOfAlbum | Track | Album |
| containsTrack | Album | Track |
| hasGenre | Track | Genre |
| hasAudioProfile | Track | AudioProfile |
| profileOfTrack | AudioProfile | Track |

### Datatype Properties

Datatype properties store descriptive and numerical information, including:

- **Track:** trackId, trackName, popularity, durationMs, explicit
- **Artist:** artistId, artistName
- **Album:** albumId, albumName
- **Genre:** genreName
- **Audio Features:** danceability, energy, loudness, acousticness, valence, tempo

## 🔍 6. SPARQL Queries

Four SPARQL queries were implemented and successfully executed against the generated knowledge graph.

| Query | Purpose |
|---|---|
| Query 1 | Retrieves the top 10 most popular tracks with their album names |
| Query 2 | Retrieves the first 20 available music genres |
| Query 3 | Retrieves artists, genres, and audio profile metrics for "I'm Good (Blue)" |
| Query 4 | Retrieves high-energy, danceable pop tracks with popularity >= 80 |

These queries demonstrate how semantic relationships can be used to retrieve meaningful information from the knowledge graph.

## 🕸️ 7. Graph Visualization

NetworkX and Matplotlib, with a Pillow fallback renderer, were used to visualize a representative sample of the Music Knowledge Graph.

The visualization is centered on the track **"I'm Good (Blue)"** and contains:

- 10 nodes
- 9 edges

**Note:** The generated PNG represents a sample visualization rather than all 382,651 RDF triples. This keeps the graph readable and understandable.

## 📁 8. Project Structure

```text
music-knowledge-graph/
│
├── data/
│   ├── tracks.csv
│   ├── artists.csv
│   ├── albums.csv
│   └── audio_features.csv
│
├── src/
│   ├── ontology.py
│   ├── build_graph.py
│   ├── queries.py
│   └── visualize.py
│
├── output/
│   ├── music_ontology.owl
│   ├── music_knowledge_graph.ttl
│   └── music_knowledge_graph.png
│
├── check_data.py
├── requirements.txt
├── README.md
├── RATIONALE.md
├── Music_Knowledge_Graph_Presentation.pptx
└── .gitignore
```

### File Descriptions

| File / Folder | Purpose |
|---|---|
| data/ | Contains Spotify music CSV datasets |
| src/ontology.py | Creates the OWL ontology |
| src/build_graph.py | Constructs the RDF knowledge graph |
| src/queries.py | Executes SPARQL queries |
| src/visualize.py | Generates graph visualization |
| check_data.py | Validates CSV files and displays dataset information |
| output/ | Stores generated ontology, knowledge graph, and visualization |
| requirements.txt | Contains required Python libraries |
| RATIONALE.md | Explains the technical decisions behind the project |

## ⚙️ 9. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/music-knowledge-graph.git

cd music-knowledge-graph
```

Replace `YOUR-USERNAME` with your GitHub username.

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Validate Dataset Files

```bash
python check_data.py
```

### Step 4: Create the OWL Ontology

```bash
python src/ontology.py
```

This generates:

`output/music_ontology.owl`

### Step 5: Build the Knowledge Graph

```bash
python src/build_graph.py
```

This script loads the ontology and CSV datasets, creates RDF entities and semantic relationships, and generates:

`output/music_knowledge_graph.ttl`

### Step 6: Execute SPARQL Queries

```bash
python src/queries.py
```

This executes the four implemented SPARQL queries.

### Step 7: Generate Graph Visualization

```bash
python src/visualize.py
```

This generates:

`output/music_knowledge_graph.png`

**Important:** Execute the scripts in the specified order because some steps depend on the outputs generated by previous steps.

## 🛠️ 10. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| RDFLib | RDF graph construction and ontology creation |
| RDF | Knowledge representation using triples |
| OWL | Ontology and semantic modeling |
| SPARQL | Semantic knowledge graph querying |
| NetworkX | Graph structure and relationships |
| Matplotlib | Graph visualization |
| Pillow | Alternative PNG rendering |

## 📚 11. Dataset Source

The project uses the publicly available Spotify Tracks Dataset:

**Dataset:** Spotify Tracks Dataset by maharshipandya

https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset

The dataset was filtered to include popular tracks with popularity >= 55.

## 👨‍🎓 12. Author & Academic Information

| Information | Details |
|---|---|
| **Author** | Muhammad Saqib |
| **Class** | 120 |
| **Department** | Artificial Intelligence |
| **Course** | Knowledge Based Systems (KBS) |
| **Instructor** | Muhammad Ishaq |
| **Project Title** | Music Knowledge Graph |
| **Project Type** | Academic Assignment |

---

## 🎯 Project Objective

The main objective of this project is to demonstrate the practical application of Knowledge-Based Systems and Semantic Web technologies by transforming structured music datasets into an interconnected, queryable knowledge graph.

Through RDF, OWL, and SPARQL, this project demonstrates how knowledge can be represented, connected, queried, and visualized in a meaningful way.

**Developed by Muhammad Saqib | Artificial Intelligence | Class 120**
