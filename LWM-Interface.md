`get_player(player) ->`
```json
{
    'id': <int>,
    'name': <str>,
    'description': <str>,
    'url': {
        'ru': <str>,
        'com': <str>
    },
    'clans': [
        {
            'id': <int>,
            'name': <str>,
            'url': {
                'ru': <str>,
                'com': <str>
            }
        },
        ...
    ]
}
```

`get_clan(clan) ->`
```json
{
    'id': <int>,
    'name': <str>,
    'description': <str>,
    'url': {
        'ru': <str>,
        'com': <str>
    },
    'members': [
        {
            'id': <int>,
            'name': <int>,
            'level': <int>,
            'event_points': <int>,
            'event_status': 'green' v 'blue',
            'url': {
                'ru': <str>,
                'com': <str>
            }
        },
        ...
    ]
}
```