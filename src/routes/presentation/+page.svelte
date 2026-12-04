<script>
  const presentations = [
    { 
      titre: "L’exposition face au constat d’état : le meshwork comme approche de conservation-restauration",
      evenement: "Forum doctoral Doc-Inter, Université de MontréaL",
      date: "2026-12-04",
      url: "https://contributions.zoerenaudie.com/2026forumdoc/"
    },{ 
      titre: "Humanités numériques et patrimoine culturel : enjeux et perspectives",
      evenement: "Université de MontréaL",
      date: "2026-11-11",
      url: "https://contributions.zoerenaudie.com/2026coursTheoriesNum/"
    },{ 
      titre: "Histoire de l'art et muséologie numériques  : outils, collections, données",
      evenement: "Université d'Ottawa",
      date: "2026-10-16",
      url: "https://contributions.zoerenaudie.com/2026coursOttawa/"
    },{
      titre: "Exhibitions as Data : Mapping the Invisible Threads of a Relational and Processual Heritage",
      evenement: "DH2026",
      date: "2026-07-29",
      url: "https://contributions.zoerenaudie.com/2026dh/"
    },{
      titre: "Documentation des collections autochtones : enjeux éthiques et numériques",
      evenement: "MSL6526 - Séminaire de Muséologie Numérique Université de Montréal",
      date: "2026-06-25",
      url: "https://contributions.zoerenaudie.com/2026CADtoLOD/"
    },{
      titre: "Display : une infrastructure sémantique pour la documentation des accrochages",
      evenement: "Humanistica 2026",
      date: "2026-05-22",
      url: "https://contributions.zoerenaudie.com/2026humanistica/"
    },{
      titre: "Présentation de l’ontologie et l’outil **Display**",
      evenement: "Midi-causerie Ouvroir",
      date: "2025-10-05",
      url: "https://contributions.zoerenaudie.com/midicauserie/"
    },{
      titre: "Documenting Exhibitions with the Semantic Web",
      evenement: "Ouvroir",
      date: "2024-12-17",
      url: "https://contributions.zoerenaudie.com/documenting/"
    },{
      titre: "Atelier Display : documenter des accrochages de collection à l’aide d’une approche ontologique",
      evenement: "Ouvroir",
      date: "2024-10-28",
      url: "https://contributions.zoerenaudie.com/atelier/"
    },{
      titre: "Documenting exhibition and collection displays: an ontological approach",
      evenement: "DH 2024",
      date: "2024-08-07",
      url: "https://contributions.zoerenaudie.com/dh2024/"
    }
  ];
</script>

<h1>Présentations</h1>

<p>Les présentations sont inspirées du modèle en reaveal.js de l'Ouvroir mis en place par David Valentine.</p>

<ul>
  {#each presentations as p}
    <li>
      <a href={p.url} target="_blank">{p.titre}</a>
      <span>{p.evenement} — {p.date}</span>
    </li>
  {/each}
</ul>