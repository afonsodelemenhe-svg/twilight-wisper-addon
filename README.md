# Twilight Wisper Add-on

Pacote Bedrock Edition para a entidade crossover `crossover_expansion:twilight_wisper`.

## Estrutura

- `behavior_pack/` — comportamento, entidades e eventos da entidade.
- `resource_pack/` — manifesto, recursos visuais e definição do cliente.
- A entidade usa temporariamente a geometria e textura da pig do jogo até serem substituídas por modelos e texturas próprias.

## Instalação

1. Compacte `behavior_pack` em um arquivo `.mcpack` ou importe a pasta no Minecraft Bedrock.
2. Compacte `resource_pack` em outro `.mcpack`.
3. Ative ambos no conteúdo ou nas configurações do mundo.
4. Adicione o Behavior Pack primeiro e o Resource Pack em seguida.

O arquivo [comando de spawn](https://minecraft.wiki/w/Commands/summon) é:

```mcfunction
/summon crossover_expansion:twilight_wisper
```

## Dependências externas

O comportamento atual referencia recursos externos:

- `biomes_beyond:jacaranda_lamp`
- `biomes_beyond:copper_torch`
- `biomes_beyond:banana`
- `biomes_beyond:jacaranda_leaf_particles`

Instale o pacote **Biomes Beyond** ou remova/substitua esses identificadores se ele não estiver presente.

## Próximos passos

- Criar geometria própria para a Twilight Wisper.
- Adicionar textura e modelo em `resource_pack/textures/entity/` e `resource_pack/models/entity/`.
- Configurar animações e controlador de renderização personalizados.
- Validar o JSON no Minecraft Bedrock ou no behavior pack validator.

## Arquivos principais

- [behavior_pack/manifest.json](behavior_pack/manifest.json)
- [behavior_pack/entities/twilight_wisper.json](behavior_pack/entities/twilight_wisper.json)
- [resource_pack/manifest.json](resource_pack/manifest.json)
- [resource_pack/entity/twilight_wisper.entity.json](resource_pack/entity/twilight_wisper.entity.json)
