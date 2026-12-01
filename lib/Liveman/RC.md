!ru:en
# NAME

Liveman::RC - создаёт и считывает конфигурационный файл `livemanrc.md`

# SYNOPSIS

```perl
use Liveman::RC;

my $rc = Liveman::RC->new;

$rc->livemanrc  # -> "livemanrc.md"
$rc->{option}{'without-diff'}  # -> 0
```

# DESCRIPTION

Модуль отвечает за `livemanrc.md` — файл с опциями по умолчанию для `liveman`.

Файл содержит секцию `# OPTIONS`, в которой каждая опция записана пунктом списка с чекбоксом:

```markdown
# OPTIONS

Adds version to `requires` by outputting `-D`/`--cpanfile` and `-d`/`--diff-cpanfile`.

* [ ] with-version

Generate tests without `String::Diff`/`Data::Dumper`/`Term::ANSIColor` helpers.

* [X] without-diff
```

* `[X]` — опция применяется;
* `[ ]` — опция не применяется;
* `[X] option: value` — опция применяется со значением `value` (для нелогических опций).

Опции командной строки (`-w`/`-W`, `-v`/`-V`) переопределяют значения из файла.

# SUBROUTINES

## new (%param)

Конструктор. Инициализирует известные опции (`option`) и их описания (`remark`):

```perl
my $rc = Liveman::RC->new;

$rc->{option}{'with-version'}   # -> 0
$rc->{option}{'without-diff'}   # -> 0
```

Можно создавать с другим путём к файлу:

```perl
Liveman::RC->new(livemanrc => "sub/custom.md")->livemanrc  # => sub/custom.md
```

## livemanrc ()

Возвращает путь к конфигурационному файлу (по умолчанию `livemanrc.md`):

```perl
Liveman::RC->new->livemanrc  # -> "livemanrc.md"
```

## load ()

Считывает `livemanrc.md` (если он есть) и заполняет `option` значениями из секции `# OPTIONS`. Если файла нет — ничего не меняет.

File livemanrc.md:
```markdown
# OPTIONS

* [X] with-version

* [ ] without-diff
```

```perl
my $rc = Liveman::RC->new->load;
$rc->{option}{'with-version'}   # -> 1
$rc->{option}{'without-diff'}   # -> 0
```

Отсутствующие в файле опции сохраняют значения по умолчанию. Неизвестная опция вызывает предупреждение.

## update ()

Создаёт `livemanrc.md`, если его нет, или дописывает в секцию `# OPTIONS` недостающие опции, не трогая уже описанные.

Создание с нуля — файл содержит все известные опции:

```perl
unlink 'livemanrc.md';
Liveman::RC->new->update;

my $rc_content = do { open my $f, '<:encoding(UTF-8)', 'livemanrc.md' or die $!; local $/; <$f> };
$rc_content =~ /\* \[ \] with-version/  # -> 1
$rc_content =~ /\* \[ \] without-diff/  # -> 1
```

Дописывание недостающей опции в существующую секцию:

```perl
open my $f, '>:encoding(UTF-8)', 'livemanrc.md' or die $!;
print {$f} "# OPTIONS\n\nMy custom description.\n\n* [X] with-version\n\n#\n";
close $f;

Liveman::RC->new->load->update;

my $upd = do { open my $g, '<:encoding(UTF-8)', 'livemanrc.md' or die $!; local $/; <$g> };
$upd =~ /My custom description/          # -> 1
$upd =~ /\* \[X\] with-version/          # -> 1
$upd =~ /\* \[ \] without-diff/          # -> 1
```

Повторный вызов `update` идемпотентен:

```perl
my $before = do { open my $f, '<:encoding(UTF-8)', 'livemanrc.md' or die $!; local $/; <$f> };
Liveman::RC->new->load->update;
my $after = do { open my $f, '<:encoding(UTF-8)', 'livemanrc.md' or die $!; local $/; <$f> };
$before eq $after  # -> 1
```

# AUTHOR

Yaroslav O. Kosmina <dart@cpan.org>

# LICENSE

⚖ **GPLv3**

# COPYRIGHT

The Liveman::RC module is copyright © 2026 Yaroslav O. Kosmina. Rusland. All rights reserved.
