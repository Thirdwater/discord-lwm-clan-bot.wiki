`discord-config.json`
```yaml
{
    'main_clan': {
        'id': <int>,
        'name': <str>
    },
    'family_clans': {
        'clan_id' <str>: {
            'id': <int>,
            'name': <str>
        },
        ...
    },
    'use_verification_code': <bool>,
    'verification_channel': {
        'id': <int>,
        'name': <str>,
        'category': {
            'id': <int>,
            'name': <str>
        }
    },
    'output_channel': {
        'id': <int>,
        'name': <str>,
        'category': {
            'id': <int>,
            'name': <str>
        }
    }
}
```

`members-record.json`
```yaml
{
    'member_id' <str>: {
        'id': <int>,
        'name': <str>,
        'verified': <bool>,
        'verification_code': <str>,
        'clans': {
            'clan_id' <str>: {
                'id': <int>,
                'name': <str>
            },
            ...
        }
    },
    ...
}
```