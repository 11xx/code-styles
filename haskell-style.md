# Haskell style

Three parts. The first is presentation: layout, alignment, naming, comments.
The second sets the language edition, compiler, toolchain and warnings. The
third fixes the idioms code is written in: how failure, text, external data,
effects and state are represented. Its first rule is that Haskell is written as
Haskell, never translated or transliterated from another language, imperative
ones above all. Module decomposition and other engineering decisions outside
these stay with whoever is writing the code.

The presentation part is derived from `mpd-current-json` and `torange-bot` as
the primary references,
`marmitas/backend/api` as a secondary one, and `hypr-get-current-monitor-workspace`
for script-shaped code. Loosely based on the
[Kowainik style guide](https://kowainik.github.io/posts/2019-02-06-style-guide),
not strictly.

When two observed forms conflict, the newer one wins; both are noted. Some
forms in those codebases are tooling output rather than authored style, and
this guide says so where it matters.

## The one rule behind most of the others

**Columns carry meaning.** Where consecutive lines do the same kind of thing,
they line up, and the eye reads down a column instead of parsing each line. This
is the most recognizable property of the code and it is worth the whitespace.

```haskell
vUsername     <- fromConfOrDie      conf.username                         "ERROR: Username not provided."
vPassword     <- fromFileOrEnvOrDie conf.passwordFile passwordEnv         "ERROR: Password not provided."
vClientId     <- fromConfOrDie      conf.clientId                         "ERROR: Client ID not provided."
vClientSecret <- fromFileOrEnvOrDie conf.clientSecretFile clientSecretEnv "ERROR: Client secret not provided."
```

Alignment applies to binder names, operators, arguments and trailing strings —
whatever forms a run. A line long enough to break the column is allowed to break
it; the run resumes after.

Alignment is for runs of parallel lines. Do not align across unrelated
definitions, and do not preserve a column that only one line still needs.

## Indentation

Two spaces is the base unit. Four appears for import and export list
continuations. Tabs never.

## Pragmas

One per line, at the very top, before the module header.

```haskell
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE RecordWildCards #-}
```

The record dialect (`DuplicateRecordFields`, `NoFieldSelectors`,
`OverloadedRecordDot`) is not repeated here; it lives in the cabal file, see
Records below.

## Module header

Export lists use **leading commas**, four-space indent, and `) where` closing
the list.

```haskell
module MPD.Current.JSON.Types
    ( Tags(..)
    , TagField(..)
    , Status(..)
    ) where
```

A two-space indent with `where` on its own line appears in older code and is
acceptable; prefer the form above in new code.

A single short export goes on one line, with spaces inside the parens:

```haskell
module Main ( main ) where
```

## Imports

Import lists use **leading commas**, like export lists, at a four-space indent.

```haskell
import Options
    ( execParser
    , NextSongFlag(IncludeNextSong, NoNextSong, OnlyNextSong)
    , Opts(..)
    , optsParserInfo )
```

A trailing-comma form appears widely in these codebases:

```haskell
import Options
    ( execParser,
      NextSongFlag(IncludeNextSong, NoNextSong, OnlyNextSong),
      Opts(..),
      optsParserInfo )
```

That is HLS output — what the editor writes when it expands an import list to
resolve a warning — not the intended style. Leave it where it sits rather than
churning a file to convert it, and write new imports with leading commas.

Short lists stay on one line with spaces inside the parens:

```haskell
import Data.Maybe ( fromMaybe, listToMaybe )
```

Qualified imports use the postfix form, and `qualified` aligns across a run of
related modules:

```haskell
import Data.Text          qualified as T
import Data.Text.Encoding qualified as TE
```

Project modules come first, then a blank line, then external packages. Further
blank lines may subdivide either group.

## Types

Records: leading commas, field names aligned, `::` aligned, closing brace on its
own line. Strictness annotations on fields are normal.

```haskell
data Tags = Tags
  { artist          :: !(Maybe TagField)
  , artistSort      :: !(Maybe TagField)
  , album           :: !(Maybe TagField)
  , albumArtist     :: !(Maybe TagField)
  }
  deriving stock (Show, Eq, Generic)
```

`} deriving (Show, Eq)` on the closing line also appears; the separate `deriving`
line is preferred in newer code, as are explicit deriving strategies.

Sum types put the first constructor on the `=` line and align `|` beneath it:

```haskell
data TagField = SingleTagField !String
              | MultiTagField ![String]
  deriving stock (Show, Eq, Generic)
```

Record construction mirrors the declaration, aligned on `=`:

```haskell
mkStatus st = Status
  { state          = MPDPlaybackState st.state
  , repeat         = st.repeat
  , duration       = snd <$> st.time
  , elapsedPercent = calcElapsedPercent st.time
  }
```

A record update names the record it updates, and aligns the same way when it
touches more than one field:

```haskell
verdict
  { Verdict.actor      = who
  , Verdict.onBehalfOf = Nothing
  }
```

## Signatures

Every top-level binding gets a type signature. Short ones sit on one line above
the definition. Long ones break with the leading `::` and `->` on their own
lines, two-space indented, with the name alone on the first line:

```haskell
httpAccessTokenRequest
  :: Manager
  -> String
  -> String
  -> IO (Either (Y.Value, String) Y.Value)
```

Local `where` bindings carry signatures when the type is not obvious.

## Definitions

Operators lead their continuation lines, and `=` may itself start one. This
reads as a pipeline with the operator visible at the left margin:

```haskell
toNormalized txt charFilter sep
  = removeAccents txt
  & T.toLower
  & T.words
  & map (T.filter charFilter)
  & filter (not . T.null)
  & T.intercalate (T.singleton sep)
```

```haskell
optsParser
  = Opts
  <$> portOptParser
  <*> hostOptParser
  <*> passOptParser
```

The same applies to `$` chains inside an expression:

```haskell
SingleTagField
$ singleValueToString
$ listToMaybe
$ fromMaybe [] val
```

Multiple equations align their `=`, padding patterns to match:

```haskell
maybePathNextPlaylistSong (Left _)        = Nothing
maybePathNextPlaylistSong (Right [])      = Nothing
maybePathNextPlaylistSong (Right (_:_:_)) = Nothing
maybePathNextPlaylistSong (Right [s])     = Just $ MPD.toString $ MPD.sgFilePath s
```

`case` alternatives align the same way:

```haskell
getTag tag (Next song) =
  case song of
    Right [s] -> songToTagField tag s
    Left _    -> SingleTagField Nothing
    _any      -> SingleTagField Nothing
```

An ignored binder that still carries meaning is named, underscore-prefixed —
`_any` above, not a bare `_`.

Guards go at two spaces with the body on the following line when it does not
fit:

```haskell
tagSingleOrList val
  | fmap length val == Just 1 = SingleTagField (f val)
  | fmap length val >  Just 1 = MultiTagField (g val)
  | otherwise                 = SingleTagField Nothing
```

`where` sits alone on its line, bindings indented beneath it:

```haskell
songToTagField tag song = tagSingleOrList (MPD.sgGetTag tag song)
  where
    tagSingleOrList :: Maybe [MPD.Value] -> TagField
    tagSingleOrList val = ...
```

Operator fixity is declared immediately after the operator's definition:

```haskell
key .=? Just value = Just (key .= value)
_   .=? Nothing    = Nothing
infixr 8 .=?
```

## Haddock and comments

Multi-paragraph documentation uses a block comment, with `{- |` and `-}` each on
their own line and the text unindented:

```haskell
{- | Helper for building a JSON object where 'Data.Maybe.catMaybes'
drops the entries that are 'Nothing'.

Meant for use with the '(.=?)' operator.
-}
objectMaybes :: [Maybe Pair] -> Value
```

One to three lines use `-- |`. Trailing documentation on record fields and
constructors uses `-- ^` after two spaces:

```haskell
data Opts = Opts
  { port :: Integer  -- ^ Port to connect.
  , host :: String   -- ^ Host address to connect.
  }
```

Inside Haddock: `'Module.identifier'` for references, `@code@` for inline code
and types, and fenced `@ ... @` blocks for examples, often under an
`==== __Example__:` heading with a `ghci>` session.

A distinctive habit worth keeping: identifiers are sometimes quoted
Emacs-style, opening with a backtick and closing with a single quote —
`` `getStatusField' ``. It appears throughout the primary references.

Ordinary comments are lowercase and terse. Short lowercase section dividers
separate regions of a module:

```haskell
-- socket loop
```

Inline comments follow two spaces and do not get padded into a column unless
they are part of an aligned run:

```haskell
  & T.words  -- strip spaces between words
```

`TODO` is written bare and uppercase, with the note after it.

## Naming

camelCase for values, PascalCase for types and constructors. Builders take an
`mk` prefix — `mkStatus`, `mkPlaylist`, `mkFile`. Record fields are bare, named
by what they hold (`actor`, `revision`, `kind`), with a record's own identifier
as `<record>Id` when it carries one; the prefixed form (`optPort`, `mpdFile`)
appears in older code and is not written in new code. The section below says
what makes bare names work.

## Records: dot access, no selectors

Read a field with `OverloadedRecordDot` — `verdict.actor`, `map (.actor)
verdicts` — and disable the generated selectors with `NoFieldSelectors`, so a
field name is never also a top-level function and `head`, `read`, or `id` can
name a field without shadowing anything. `DuplicateRecordFields` lets every
record name its fields by meaning rather than by where they live.

Those three are the package's dialect, declared once as `default-extensions`
in the cabal `common` stanza rather than repeated at the top of every module.
Every other extension stays a per-module pragma.

Two consequences, both mechanical:

- Dot access resolves through the field, so the field must be in scope, and
  qualified is enough: `import Ledger.Verdict qualified as Verdict` makes
  `verdict.actor` work without unqualifying anything. Construction and
  pattern matching on a known constructor also accept fields that are in
  scope only qualified.
- A record update names its record: `verdict { Verdict.actor = who }`. Under
  `DuplicateRecordFields` an unqualified update of a field two records share
  is an error at `-Werror` (`-Wambiguous-fields`: the type-directed
  disambiguation GHC is removing), and the qualifier resolves it only when
  the record is alone under that qualifier. So a record that is ever updated
  owns a module, imported unqualified for its type and constructor and
  qualified under the record's own name for updates. Records nobody updates
  may share a module.

`RecordWildCards` still works without selectors, but a wildcard binds every
field name locally and shadows whatever shares one; prefer dot access, and
reserve `{..}` for constructing a record from same-named local bindings.

## Whitespace

One blank line between top-level definitions. Two after the import block. A
blank line inside a `do` block separates phases of the computation; consecutive
related bindings stay together so their columns read as a table.

No trailing whitespace. Files end with a newline.

---

# Using modern Haskell

Extensions are part of the language, and GHC is the language — there is no
separate "vanilla Haskell" worth constraining new code to. Reach for what the
compiler offers when it makes the code clearer or the types stronger.

**Language edition: GHC2024.** It rolls the extensions that were already being
enabled one by one into the default. Enable anything beyond it per-module, as a
pragma, in the order shown above.

**Compiler: GHC 9.12.x.** It supports GHC2024, has HLS available, and is the
newest version already exercised across these projects. GHC 9.14 is newer but
its tooling support lags; 9.10 is the conservative fallback.

**Toolchain: ghcup.** It manages parallel GHC, cabal and HLS installs and makes
moving between them cheap.

**Warnings: `-Wall`, and treat them as errors in new projects.** A warning that
is allowed to accumulate is a warning nobody reads. Where the code's guarantees
live in exhaustive case analysis, an incomplete-pattern warning is a silent
correctness hole and belongs in the error set. Two consequences worth knowing
before the first build: `-Wx-partial` refuses `head`, `last`, `tail`, and
`init`, so a "newest of a list" is a `Maybe` or a `NonEmpty`; and `-Worphans`
puts an instance in the module of its class or its type, so a generator or
shrinker sits beside the type it generates rather than in a test driver.

Extensions that earn their place routinely in this code, listed so they are not
rediscovered each time: `OverloadedStrings`, `OverloadedRecordDot`,
`NoFieldSelectors`, `DuplicateRecordFields`, `DerivingStrategies`, `DerivingVia`,
`DataKinds`, `LambdaCase`, `QuasiQuotes` and `TemplateHaskell` where a library
requires them.

---

# Writing Haskell, not a translation

**Never translate or transliterate another language into Haskell, and above all
not an imperative one.** Code shaped by Rust, Go, Python, TypeScript, C or Java
compiles in Haskell and still reads as that language. Failure is threaded by
hand, errors are strings, data is checked where it is used instead of decoded
where it arrives, logic sits in long `IO` procedures, and state is spread over
mutable cells. Designs that are idiomatic elsewhere count too: a class
hierarchy, a builder object, an interface per service, a loop over indices.
None of them is a reason to write that shape in Haskell.

Porting means porting behaviour. When a feature comes from code in another
language, that code says what the program must do: its inputs, outputs,
effects, edge cases and failures. It never says how the Haskell is structured.
Read it for the contract, then write the Haskell from the contract, as if the
original had never been seen. A port that keeps the original's function
boundaries, loop structure or variable flow has transliterated it.

The rules below name the Haskell shape for each of those habits.

## Failure composes through a monad

Code that can fail inside a monad runs in `ExceptT e m`, or in a monad built
for the job such as a decoder, so a failure short-circuits through `>>=`. A
`case` arm that only re-wraps a `Left` (`Left e -> pure (Left e)`) means that
monad is missing. Pure code uses `Either e` as the monad it already is,
through `do`, `traverse` and `for`. An imperative algorithm in `ST` that can
refuse runs in `ExceptT e (ST s)`.

```haskell
importFile :: Store -> FilePath -> ExceptT ImportError IO PlaylistId
importFile store path = do
  bytes    <- withExceptT Unreadable (readSource path)
  document <- liftEither (first Malformed (decode bytes))
  withExceptT StoreFailed (insertPlaylist store document)
```

`runExceptT` appears where the failure is handled, usually once per entry
point.

## Errors are types, rendered at the edge

A failure is a constructor of an error type, carrying the values that explain
it. It becomes text only where it leaves the program: a CLI message, a log
line, an HTTP error body. A caller branches on a constructor, never on message
text, so `Either Text a`, `Either String a` and `Either ByteString a` are not
result types. A module's error type wraps the errors of the modules it calls,
rather than flattening them into its own words.

```haskell
data ImportError = Unreadable  !ReadError
                 | Malformed   !DecodeError
                 | Stale       !PlaylistId !Revision
                 | StoreFailed !StoreError
  deriving stock (Eq, Show)

renderImportError :: ImportError -> Text
```

## Text is `Text`, bytes are `ByteString`

Anything a person reads (messages, labels, names, titles) is `Text`.
`ByteString` holds bytes whose exact form matters: captured payloads, wire
formats, digests, file contents kept verbatim. Bytes become text at one
boundary, where a failure to decode is an error of its own, and are not
converted back and forth along the way. `String` appears only where an
interface demands it, as `FilePath` does.

## Decode where data arrives

External data (a database row, a JSON document, an argument, an environment
variable, a header) is decoded once, where it enters, into a type whose values
are only the valid ones. The rest of the program never sees the raw form, and
the decoder owns both the shape and the failure. A row matched by shape in the
middle of logic, or a string compared deep inside a function, means the
boundary leaked. This is
[parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/).

- A query is its SQL paired with its row decoder, defined together.
- A closed set of values is a sum type, parsed once from its wire spelling;
  logic compares constructors.
- An identifier is a newtype, or one phantom-typed newtype shared by every
  kind of identifier. It is never a `type` alias of `Text` or `Int`, so two
  kinds of ID cannot trade places.

```haskell
data Query params row = Query
  { sql    :: !Text
  , encode :: !(params -> [SqlValue])
  , decode :: !([SqlValue] -> Either DecodeError row)
  }
```

## Decide purely, perform in `IO`

Decisions are pure functions over values, and `IO` carries out what they
decided. An `IO` procedure whose logic lives in its `where` helpers is a
script. Split it into a pure step that computes what to do (a plan, a list of
effects, the next state) and a short loop that performs it. The deciding part
can then be tested without a world to run in. Length is the visible symptom:
question any definition longer than a screen. Table-shaped definitions, such as
a style sheet or a `\case` dispatch over constructors, are exempt.

## State is one value

A program's mutable state lives in one place: a single `IORef`, `TVar` or
`MVar` holding a record, or a `StateT` over the loop. It changes by a pure
function from the old value to the new one. Separate mutable cells drift into
combinations the types never allowed, and each reader sees a different moment
of them. State shared across threads, with an invariant that spans fields, is a
`TVar` updated in one `atomically`.

```haskell
step :: Event -> Model -> (Model, [Effect])

loop :: IORef Model -> Event -> IO ()
loop ref event = do
  effects <- atomicModifyIORef' ref (step event)
  traverse_ perform effects
```
