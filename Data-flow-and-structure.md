The app works on one high level cube object. The UI and Service display and manipulate this object. 

Rough structure:

`
{
  name: string,
  description: string,
  cards: Card[],
  archetypes: Archetype [],
  ratings: Rating[],
}
`

Notes: Given this concept it maybe a good idea to use a state management library.