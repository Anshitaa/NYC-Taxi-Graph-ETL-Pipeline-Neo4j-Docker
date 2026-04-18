# NYC Taxi Graph ETL Pipeline — Neo4j, Python & Docker

## Overview
Built an end-to-end ETL pipeline that ingests NYC Yellow Taxi trip data from Parquet files, transforms it into a graph data model, and loads it into Neo4j. Implemented graph algorithms (BFS and PageRank) using the Neo4j Graph Data Science (GDS) library to analyze location connectivity and trip flow patterns across NYC boroughs.

## Skills Demonstrated
- **Graph Databases (Neo4j)** — node/relationship modeling, Cypher queries, GDS library
- **ETL Pipeline Development** — Parquet ingestion → data transformation → graph loading
- **Graph Algorithms** — Breadth-First Search (BFS), PageRank for node importance ranking
- **Docker** — containerized Neo4j deployment and data pipeline orchestration
- **Python** — `pyarrow`, `pandas`, `neo4j` driver for data engineering
- **Data Modeling** — translating tabular trip data into graph nodes and relationships

## Tech Stack
`Neo4j` · `Python` · `Docker` · `PyArrow` · `Pandas` · `Cypher` · `Neo4j GDS`

## Architecture
```
Parquet File (NYC Taxi Trips)
        ↓
   data_loader.py (ETL)
   - Read with PyArrow
   - Filter to Bronx locations
   - Clean & transform
        ↓
   Neo4j Graph DB (Docker)
   - Location nodes (pickup/dropoff zones)
   - CONNECTS relationships (distance, fare, timestamps)
        ↓
   interface.py (Graph Analytics)
   - BFS: shortest path between locations
   - PageRank: most central/important locations
```

## What Was Built

### ETL Pipeline (`data_loader.py`)
- Reads NYC taxi `.parquet` files using PyArrow
- Filters and cleans trip data (Bronx borough, valid fares/distances)
- Creates `Location` nodes for each unique pickup/dropoff zone
- Creates weighted `CONNECTS` relationships with `distance`, `fare`, `pickup_dt`, `dropoff_dt` properties
- Handles retry logic for Docker container startup timing

### Graph Analytics (`interface.py`)
- **BFS Traversal** — finds the shortest path between any two NYC locations through the trip graph
- **PageRank** — ranks locations by importance/centrality in the trip network (identifies the most "connected" hubs)

## How to Run
```bash
# Start Neo4j in Docker
docker build -t nyc-taxi-graph .
docker run -p 7474:7474 -p 7687:7687 nyc-taxi-graph

# Run ETL pipeline
python data_loader.py

# Run graph analytics
python interface.py
```

## Files
| File | Description |
|------|-------------|
| `data_loader.py` | ETL pipeline: Parquet → Neo4j graph loader |
| `interface.py` | BFS and PageRank graph algorithm implementations |
| `tester.py` | Test suite for validating graph queries |
| `Dockerfile` | Docker container configuration for Neo4j + pipeline |
| `report.pdf` | Full project report with graph visualizations and results |
