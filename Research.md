# Git

## What is Git?
Git is one of the most widely used version control systems. It manages all of the changes at repositories and index them. You can think that like a change log. When every commit, it creates new index numbers and it lives at repository for ever if you don't rebase it. Also it helps to contributing for multi-person projects.

## Git Commands
Some of the most commonly used git commands are:

`git init`
This command initialize git repository at current folder.

`git clone`
This command clone git repository from another git repository. It does not only network connection, another git repository at disk can be remote also

`git add`
This command add update index with pointed folder or file for next commit. It can be used as git add foo (points file) or git add . (points all of the folder)

`git commit`
This command creates new index with last changes. The index numbers and changes in commit are immutable. Commit messages are highly recommended for better git usage

`git branch`
This command creates new branch for current repository. Branches are used for isolated development area.

`git checkout`
This command is using for nacigating between branches and also it moves 'HEAD' of repository

`git merge`
This command merges branches. It depends on which branch the last checkout was at.

`git pull`
This command pull the all of the data from remote with repository and merges with current branch at local disk.

`git push`
This command push HEAD to the remote repository.


# Wikidata

## What is Wikidata?

Wikidata is project for knowledge database which is operated by Wikimedia same with Wikimedia. People or machines can queries data from here. There are multiple API options such as sparql or graphql. I examined GraphQL API for this wiki.

## Querys

You can use this [this website](https://tptools.toolforge.org/wdql.html) 

### Query with item id

You can directly query with item id

> Input
``` 
{
  item(id: "Q5") {
    id
    labels(languages: ["en"]) {
      value
      language
    }
    descriptions(languages: ["en"]) {
      value
      language
    }
  }
}
``` 

> Output

``` 
{
  "data": {
    "item": {
      "id": "Q5",
      "labels": [
        {
          "value": "human",
          "language": "en"
        }
      ],
      "descriptions": [
        {
          "value": "any single member of Homo sapiens, unique extant species of the genus Homo",
          "language": "en"
        }
      ]
    }
  }
}
``` 

### Query with different languages

You can add different languages to your query

> Input
``` 
{
  item(id: "Q5") {
    id
    labels(languages: ["en","tr"]) {
      value
      language
    }
    descriptions(languages: ["en","tr"]) {
      value
      language
    }
  }
}
``` 

> Output

``` 
{
  "data": {
    "item": {
      "id": "Q5",
      "labels": [
        {
          "value": "human",
          "language": "en"
        },
        {
          "value": "insan",
          "language": "tr"
        }
      ],
      "descriptions": [
        {
          "value": "any single member of Homo sapiens, unique extant species of the genus Homo",
          "language": "en"
        },
        {
          "value": "Homo cinsinin mevcut tek türü olan Homo sapiens'in her bir üyesi",
          "language": "tr"
        }
      ]
    }
  }
}
``` 
### Querying with Aliases

You can query also aliases of item

> Input

``` 
{
  item(id:"Q5"){
    id
    labels(languages: ["en"]) {
      value
      language
    }
    descriptions(languages: ["en"]) {
      value
      language
    }
    aliases(languages: ["en"]) {
      value
      language
    }
  }
}
``` 
> Output

``` 
{
  "data": {
    "item": {
      "id": "Q5",
      "labels": [
        {
          "value": "human",
          "language": "en"
        }
      ],
      "descriptions": [
        {
          "value": "any single member of Homo sapiens, unique extant species of the genus Homo",
          "language": "en"
        }
      ],
      "aliases": [
        {
          "value": "human being",
          "language": "en"
        },
        {
          "value": "people",
          "language": "en"
        },
        {
          "value": "individual human",
          "language": "en"
        },
        {
          "value": "nonfictional human",
          "language": "en"
        },
        {
          "value": "non-fictional human",
          "language": "en"
        },
        {
          "value": "person",
          "language": "en"
        },
        {
          "value": "individual Homo sapiens",
          "language": "en"
        },
        {
          "value": "modern human",
          "language": "en"
        }
      ]
    }
  }
}

``` 

### Querying property

For querying property you can search with property id.

> Input
``` 
{
  property(id:"p367"){
    id
    labels(languages: ["en"]) {
      value
      language
    }
    descriptions(languages: ["en"]) {
      value
      language
    }
  }
}
``` 
> Output
```
{
  "data": {
    "property": {
      "id": "P367",
      "labels": [
        {
          "value": "astronomic symbol image",
          "language": "en"
        }
      ],
      "descriptions": [
        {
          "value": "image of the symbol that identify a planet or an asteroid of the solar system",
          "language": "en"
        }
      ]
    }
  }
}
```