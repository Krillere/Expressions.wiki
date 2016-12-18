I use this grammar file in TextMate to have some highlighting:
```
{	patterns = (
		{	name = 'keyword.control.expr';
			match = '\b(AND|OR|if|switch|define|else|let|print|printLn|map|filter|print|printLn|append|null|length|indexOf|even|odd|tail|init|split|first|last|get|take|type|reverse)\b';
		},
		{	name = 'string.quoted.double.expr';
			begin = '"';
			end = '"';
			patterns = (
				{	name = 'constant.character.escape.expr';
					match = '\.';
				},
			);
		},
		{	name = 'string.quoted.single.expr';
			begin = "'";
			end = "'";
			beginCaptures = { 0 = { name = 'punctuation.definition.string.begin.expr'; }; };
			endCaptures = { 0 = { name = 'punctuation.definition.string.end.expr'; }; };
			patterns = ( { include = '#string_escaped_char'; } );
		},
		{	name = 'comment.block.expr';
			begin = '#';
			end = '\n';
			captures = { 0 = { name = 'punctuation.definition.comment.xml'; }; };
		},
		{	name = 'storage.type.expr';
			match = '\b(Int|String|Bool|Char|Float|Generic)\b';
		},
		{	name = 'constant.language.c';
			match = '\b(true|false)\b';
		},
	);
}
```

I also use a Build script bound to CMD+B. This assumes that the compiler is located at ~/.expressions/expressions
```
#!/bin/bash
[[ -f "${TM_SUPPORT_PATH}/lib/bash_init.sh" ]] && . "${TM_SUPPORT_PATH}/lib/bash_init.sh"
~/.expressions/expressions "$TM_FILEPATH"
```