`get_player(player) ->`
```yaml
{
    'id': <int>,
    'name': <str>,
    'level': <int>,
    'description': <str>,
    'url':
    {
        'ru': <str>,
        'com': <str>
    },
    'clans': {
        'clan_id' <str>: {
            'id': <int>,
            'name': <str>,
            'url':
            {
                'ru': <str>,
                'com': <str>
            }
        },
        ...
    }
}
```

`get_clan(clan) ->`
```yaml
{
    'id': <int>,
    'name': <str>,
    'description': <str>,
    'url':
    {
        'ru': <str>,
        'com': <str>
    },
    'members': {
        'member_id' <str>: {
            'clan_order': <int>,
            'id': <int>,
            'name': <int>,
            'level': <int>,
            'description': <str>
            'event_points': <int>,
            'event_status': 'green' v 'blue',
            'url':
            {
                'ru': <str>,
                'com': <str>
            }
        },
        ...
    }
}
```