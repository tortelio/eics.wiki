```erlang
-ifndef(VEICS_HRL).
-define(EICS_HRL, true).

-type todo() :: #{
        type    => todo,
        dtstamp => calendar:datetime(),
        uid => binary(),
        class => binary(),
        completed => calendar:datetime(),
        created => calendar:datetime(),
        description => binary(),
        dtstart => calendar:datetime(),
        geo => binary(),
        lastmod => calendar:datetime(),
        location => binary(),
        organizer => binary(),
        percent => integer(),
        priority => integer(),
        recurid => binary(),
        seq => integer(),
        status => binary(),
        due => calendar:datetime(),
        summary => binary(),
        url => binary(),
        duration => calendar:datetime(),
        rrule => binary(),
        attach => [binary()],
        attendee => [binary()],   %%TODO create attendee type
        categories => [binary()],
        comment => [binary()],
        contact => [binary()],
        exdate => [calendar:datetime()],
        rstatus => [binary()],
        related => [binary()],
        resources => [binary()],
        rdate => [calendar:datetime()],
        xparams => [binary()],
        ianaprops => [binary()]
       }.

-type event() :: #{
        type => event,
        dtstamp => calendar:datetime(),
        uid => binary(),
        class => binary(),
        created => calendar:datetime(),
        description => binary(),
        dtstart => calendar:datetime(),
        geo => binary(),
        lastmod => calendar:datetime(),
        location => binary(),
        organizer => binary(),
        transp => binary(),
        percent => integer(),
        priority => integer(),
        recurid => binary(),
        seq => integer(),
        status => binary(),
        due => calendar:datetime(),
        summary => binary(),
        url => binary(),
        duration => calendar:datetime(),
        rrule => binary(),
        attach => [binary()],
        attendee => [binary()],   %%TODO create attendee type
        categories => [binary()],
        comment => [binary()],
        contact => [binary()],
        exdate => [calendar:datetime()],
        rstatus => [binary()],
        related => [binary()],
        resources => [binary()],
        rdate => [calendar:datetime()],
        xparams => [binary()],
        ianaprops => [binary()]
       }.

-type calendar() :: #{
        type    => calendar,
        version => binary(),
        prodid  => binary(),
        todos   => [todo()],
        events => [event()]
       }.

-endif.
```