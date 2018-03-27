# 2018 Week 11-12

Invenio Sprint Week 11-12 Overview

### Statistics:

- ~95 developer days
- 485 commits
- 88k lines touched (33k additions, 55k deletions)

### Highlights:

- Release of Invenio v3.0.0 Release Candidate 1.
- License changed from GPL to MIT for ~30 repositories (part of v3RC1).
- Documentation for API authentication in Invenio (in OAuth2Server).
- Elasticsearch v6 support.

### Releases

- invenio: v3.0.0rc1
- invenio-access: v1.0.0
- invenio-accounts: v1.0.0
- invenio-admin: v1.0.0
- invenio-app: v1.0.0
- invenio-assets: v1.0.0
- invenio-base: v1.0.0
- invenio-cache: v1.0.0
- invenio-celery: v1.0.0
- invenio-config: v1.0.0
- invenio-db: v1.0.0
- invenio-formatter: v1.0.0
- invenio-i18n: v1.0.0
- invenio-indexer: v1.0.0
- invenio-jsonschemas: v1.0.0
- invenio-logging: v1.0.0
- invenio-mail: v1.0.0
- invenio-oaiserver: v1.0.0
- invenio-oauth2server: v1.0.0
- invenio-oauthclient: v1.0.0
- invenio-pidstore: v1.0.0
- invenio-records: v1.0.0
- invenio-records-rest: v1.0.0
- invenio-records-ui: v1.0.0
- invenio-rest: v1.0.0
- invenio-search: v1.0v.0
- invenio-search-ui: v1.0.0
- invenio-theme: v1.0.0
- invenio-userprofiles: v1.0.0
- dcxml: v0.1.1
- citeproc-py-styles: v0.1.1
- pytest-invenio: v1.0.0
- invenio-marc21: v1.0.0a8


### Backward Incompatible Changes

- invenio-oauthclient: 
    - Added creation/modification timestamps to database models. Requires upgrade of database using the included Alembic recipe. The recipe will set the creation/modification timestamp to the current date + time (same value for all rows).

- invenio-oaiserver: 
    - XSL stylesheet that allow nice rendering of the OAI-PMH feed have been removed as it was GPL licensed. [Documentation](https://invenio-oaiserver.readthedocs.io/en/latest/usage.html#xsl-stylesheet) describes how to add it back.

### Changes

- All packages:
    - License change and general repository clean up.
- cookiecutter-invenio-datamodel:
    - New template for bootstrapping data models in Invenio.
- cookiecutter-invenio-instance:
    - New template for bootstrapping new instances.
- invenio-accounts:
    - Removed Invenio-Admin dependency.
- invenio-base:
    - Documentation for CLI commands.
- invenio-config: 
    - Documentation for how to set complex values in environment variables.
- invenio-db: 
    - Changed dependency psycopg2 to psycopg2-binary due to warning message.
- invenio-indexer: 
    - Elasticsearch v6 support
- invenio-jsonschemas: 
    - Fixed functools dependency for Python 2
- invenio-marc21:
    - Elasticsearch v6 support
- invenio-oaiserver:
    - Elasticsearch v6 support
    - XSL stylesheet removal and documentation.
    - Removal of invenio-query-parser dependency
- invenio-oauth2server: 
    - Usage documentation
    - Fixed missing field length validation in form.
- invenio-oauthclient: 
    - Added timestamps to all models
    - Hide part of access token when displayed.
- invenio-pidstore: 
    - Allow modifying "control_number" field for recid minter via config.
- invenio-records-rest:
    - Usage documentation
    - Elasticsearch v6 support
    - Removed invenio-query-parser dependency.
- invenio-rest: 
    - Always install Flask-CORS dependency. Please update your install from ``invenio-rest[cors]`` to just ``invenio-rest``.
    - Add sentry event ID in error response.
    - Change from dicttoxml to xmltodict (to avoid GPL dependency).
- invenio-search-js: 
    - Upgrade jquery to v3.3.1
    - Fixed facet selection with no results
- invenio-search-ui: 
    - Fixed facet selection with no results
- invenio-search: 
    - Elasticsearch v6 support
    - Removed invenio-query-parser dependency.
- invenio: 
    - Removed provisioning scripts and docker configuration (in favour of cookiecutter-invenio-instance).
    - Bump all dependencies to v1.0.0
- pytest-invenio: 
    - Fixed click logging output with latest Flask development version.

# 2017 Week 47-48

Invenio Sprint Week 47-48 Overview

### Statistics:

- 60 developer days
- 52 commits
- 4.3k lines touched (3.1k additions, 1.2k deletions)

### Highlights:

- Elasticsearch v5 support
- Release preparation done for metadata bundle.
- Annoying Invenio-DB warnings squashed.

### Changes

- Cookiecutter-Invenio-Module:
    - Minor various fixes for build issues.
- IDUtils (v1.0.0):
    - global: fix DOI unicode issues
- Invenio-Base (v1.0.0b1)
    - Cookiecutter template removal (to be replaced by upcoming cookiecutter-invenio-instance).
    - Release checklist, docs build errors, 100% test coverage.
- Invenio-DB (v1.0.0b9)
    - **Remove annoying warning.**
- Invenio-I18N (v1.0.0b4)
    - Example app rendering on ReadTheDocs
- Invenio-Indexer (v1.0.0b1):
    - **New BulkRecordIndexer class with RecordIndexer-compatible API (to be used
      by Invenio-Records-REST).**
    - Elasticsearch v5 support.
    - Release checklist.
- Invenio-JSONSchemas (v1.0.0a7)
    - Documentation improvements.
    - Release checklist.
- Invenio-Mail (v1.0.0b1)
    - Broken docs build fix (related to Celery problem).
- Invenio-OAIServer (v1.0.0b1)
    - **Description support in Identify verb (eprints, friends etc).**
    - Elasticsearch v5 support.
    - Release checklist + documentation improvements.
    - License change PR
- Invenio-OAuth2Server (v1.0.0b3)
    - Unpinned oauthlib.
- Invenio-PIDStore (v1.0.0b2)
    - Release checklist.
- Invenio-Records-REST (v1.0.0b5)
    - **Index after create, update and delete record creation (this will later
      impact Invenio-Deposit).**
    - **Serializers refactored to be more easily composable.**
    - **Improved tombstone handling for the REST API (e.g. include removal
      reason).**
    - Elasticsearch v5 support.
    - Improved documentation.
    - Dynamic aggregations.
    - Release checklist.
- Invenio-Records-UI (v1.0.0b2)
    - Release checklist + example app docs fix for RTD.
- Invenio-Search (v1.0.0b4)
    - **Elasticsearch v5 support (via version-specific mappings).**
    - Support for creating only specific indexes.
    - CLI for listing all indexes and aliases.
- Invenio-Search-UI (v1.0.0a9)
    - Release checklist.
- Invenio-MARC21 (v1.0.0a6)
    - Elasticsearch v5 support.

## Elasticsearch 5 support

Search, Indexer, Records-REST, OAIServer and MARC21 have all been upgraded to
support Elasticsearch v2 and v5. Elasticsearch v6 is not yet support due to the
elasticsearch-dsl package not yet supporting v6 (support already merged in master
branch but not yet released).

Other Invenio packages have not yet been upgraded to Elasticsearch v5. E.g.
Records-Files, OpenAIRE, Stats, Collections, OpenDefinition, Query-Parser have
not yet been tested with Elasticsearch v5.

### Choosing version

You will need to know at install-time which version of Elasticsearch you'd like
to use. For instance to use Elasticsearch 5 you need to install Invenio-Search
like this:

```console
$ pip install invenio-search[elasticsearch5]
```

### Mappings
Due to the differences between Elasticsearch versions, we have opted for
*version-specific mappings*. This means that Invenio modules must provide a
mapping per Elasticsearch version they wish to support. E.g. today, the mapping
is placed in a directory like e.g.:

```
mappings/records/record-v1.0.0.json
```

To support Elasticsearch v2 and v5 you now need two mappings:

```
mappings/v2/records/record-v1.0.0.json
mappings/v5/records/record-v1.0.0.json
```

Note that mappings for Elasticsearch v2 may use either the ``mappings/v2``
directory or the ``mappings/`` directory like previously (for backward
compatibility).

### Adding Elasticsearch v5 support to a module

In case you have site-specific modules and would like to add Elasticsearch v5
support here's a rough guide:

- Update ``travis.yml`` to test both v2 and v5 ([example](https://github.com/inveniosoftware/invenio-indexer/pull/75/files#diff-354f30a63fb0907d4ad57269548329e3))
- Update ``setup.py`` by moving Invenio-Search dependency to ``extra_require`` ([example](https://github.com/inveniosoftware/invenio-records-rest/pull/177/files#diff-2eeaed663bd0d25b7e608891384b7298)).
- Move existing mappings and add new mappings for v5 ([example](https://github.com/inveniosoftware/invenio-records-rest/pull/177/files#diff-35e3e3c8ab14c00d11908b83ffa1fc36))
    - Most common change from v2 to v5 is the change from ``string`` type to either ``text`` or ``keyword`` type.
- Update ``docs/requirements.txt`` by adding ``elasticsearch5`` as an extra requirement to ensure ReadTheDocs builds will be fine.
- Fix any API specific calls (see below).

### Canonical way of checking for ES version.

```python
from elasticsearch import VERSION as ES_VERSION

if ES_VERSION[0] == 2:
    # ...
```

### Completion Suggesters

The Completion Suggesters have changed from v2 to v5. In v2, suggesters
supported an index-time ``payloads`` option, which was used to store and
return metadata with suggestions. In v5, completions are now returned with
their associated document in the ``_source`` field.

If you have completion suggesters for v2 you will need to make them compatible
with v5. This involves:

- API clients should read metadata from ``_source`` instead of ``payload``. For
  v2 the payload is copied to ``_source`` by Records-REST, which allows you to
  already now upgrade API clients to use the new ``_source`` field.
- On indexing, you need to add the payload only for v2.

### Elasticsearch v2 end-of-life

Elasticsearch v2 reaches end of life in
[February 2018](https://www.elastic.co/support/eol). Elasticsearch v2 support in
Invenio will be removed in Invenio v3.1, thus Invenio v3.0 will be released
with Elasticsearch v2 support and be maintained until v3.0 end of life
(currently TBD).

# 2017 Week 41-42 (finished)

### Statistics:

- 40 developer days
- 37 commits
- 2.8k lines touched (2k additions / 0.8k deletions)

### Focus:

- Metadata bundle: Finalize Invenio-Records, Invenio-Search, Invenio-JSONSchemas.
- Fix new bugs in Base/Auth bundles.

### Highlights:

- Fixed bouncing of search results (sorting of the same query could change depending on which Elasticsearch node your query would be answered by).
- JSONB now being used for record storage (Thanks to Javier for the PR).
- Rendering of JSONSchemas, meaning ``allOf`` and ``$refs`` can now be resolved on-the-fly to generate an self-contained schema for e.g. deposit forms (Thanks to Pamfilos for the PR).
- Boring fixes that makes sure we all have a stable

### Changes:

- Invenio-Records (v1.0.0b4):
  - Beta release (release checklist).
  - Changed data storage from JSON to JSONB (requires data migration and PostgreSQL v9.4+) Thanks to Javier for PR.
  - Changed signals receiver signatures (**backward-incompatible!**).
  - Fixed invalid MARC in demo records causing export errors.
  - Fixed CLI for deletion of records.
  - Fixed fractional seconds problem in MySQL causing tests to fail.
- Invenio-Search (v1.0.0b1):
  - Beta release (release checklist, documentation)
  - Fix bouncing search results.
  - Bumped Travis PostgreSQL to v9.4 to support JSONB.
- Invenio-JSONScheams (v1.0.0a7):
  - Fixed double registration of schema endpoint on both UI and API app.
  - Added support for resolving allOf and JSONRefs in JSONSchemas (thanks to Pamfilos for PR).
  - Fixed some documentation issues.
- Invenio-Records-REST (v1.0.0b3):
  - Fix bouncing search results.
  - Bumped Travis PostgreSQL to v9.4 to support JSONB.
- Invenio-OAuth2Server (v1.0.0b2):
  - Improved authorization template design (text alignment, cover page usage and display number of users).
  - Broken tests fix due to cryptography package changes.
- Invenio-DB (v1.0.0b8):
  - Alembic documentation refactored and integrated in docs.
- Invenio-Records-UI:
  - Bumped Travis PostgreSQL to v9.4 to support JSONB.
- Invenio-OAIServer (v1.0.0a14):
  - Invenio-Records signals signature compatibility.
- Invenio-App-ILS:
  - Test for ensuring all records export formats are working.

# 2017 Week 31-32 (finished)

### Statistics:

- 89 developer days
- 126 commits
- 6.6k lines touched (4.7k additions / 1.8 k deletions)

### Focus:

- Data model issues (in Invenio-Access and Invenio-OAIServer).
- Security issues (permanent sessions, remember me, content security policy).
- Working demo site (remove annoying warnings, fixed docs, SSL problems, bugs, admin interfaces, ...).

### Result:

 **Auth bundle** is now stabilised and in beta (Accounts, Access, Profiles, OAuthClient and OAuth2Server).

### Changes:

- DoJSON (v1.3.2):
  - Remove "'Undo' is experimental" warning
- Flask-Menu (v0.6.0):
  - Python 3 warnings fixes
- Invenio
  - Fixed login problem
- Invenio-Access (v1.0.0b1):
  - Reviewed module and fixed data model issues.
  - Deprecated DynamicPermission in favor of Permission (aligning with Flask-Principal's deny by default behavior)
  - Added system roles with support for any user and authenticated user (could be extended to support IP-based access control). ``ActionUsers`` was previously used for similar feature by setting ``user_id`` to ``None`` but this is no longer possible.
  - Updated administration interface.
  - Added usage documentation (https://invenio-access.readthedocs.org).
  - Fixed superuser issues.
- Invenio-Accounts (v1.0.0b8):
  - Fixed Content Security Policy issues
  - Removed remember me login support in favor of using permanent sessions (remember me support could be used to circumvent a revoked session).
  - Removed support for login via headers (enabled by Flask-Security by default).
  - Fixed Content Security Policy problems in templates.
  - Upgraded to Flask-Security v3 (thanks to @jacquire).
- Invenio-Admin (v1.0.0b3):
  - Disabled Content Security Policy on admin interface.
- Invenio-App (v1.0.0b1):
  - Adds Jinja byte code caching support.
  - iPython is now the default shell.
- Invenio-App-ILS (v1.0.0a3):
  - Added initial Selenium integration tests.
  - Fixed email sending when in debug mode.
  - Bumped all packages to latest versions.
  - Fixed Celery 4 configuration warnings.
  - Clarified force HTTPS behaviour and adapted the user guide.
- Invenio-Celery (v1.0.0b3):
  - Fixed Celery 4 configuration warnings.
- Invenio-DB (v1.0.0b8):
  - Disabled SQL statement printing when in debug mode (has to be enabled manually now).
- Invenio-I18N (v1.0.0b4):
  - Fixed Content Security Policy issues in templates.
- Invenio-OAIServer (v1.0.0a13):
  - Fixed selective harvesting by timestamp caused by Marshmallow field parsing bug. 
  - Removed updated timestamp ``_oai.updated`` from record in favor of using the record models updated date (fixes issue with selective datetime harvesting).
  - Add support for searching by spec in admin interface.
- Invenio-OAuth2Server (v1.0.0b1):
  - Added feature to show scopes related to an authorized application.
  - Added client example application to enable easier testing.
  - Added new scope ``user:email`` which when granted will return the user's email address in the access token.
  - Updated "authortize this application" template.
  - Fixed security issue that allowed obtaining a session cookie via an access token and thus bypassing scope protection.
  - Fixed Content Security Policy issues in templates.
  - Fixed issue when strings where not strictly URL encoded (better error message).
  - Fixed template rendering issues when no scopes where given and with example URLs.  
- Invenio-OAuthClient (v1.0.0b2):
  - Added admin interface for UserIdentity.
  - Fixed Flask-WTF v0.14/v0.13 CSRF validation issues.
  - Reorganized documentation to new structure.
  - Removed support for remember me feature.
  - Remove "Linked accounts" menu item when no providers where defined.
  - Fixed Content Security Policy issues in templates.
  - Fixed issue with always redirecting to "Linked accounts" after a login.
- Invenio-PIDStore (v1.0.0b2):
  - New release.
- Invenio-Search-JS (v1.2.0):
  - Fixed strict URL encoding of query strings.
  - Fixed Content Security Policy issues in CSS.
- Invenio-Search-UI (v1.0.0a7):
  - Fixed template issue.
- Invenio-Theme (v1.0.0b4)
  - Fixed Content Security Policy issues in templates.
- Invenio-Cache (v1.0.0b1):
  - New module which provided Redis/Memcahed cahing support.


### What's next?
Next Invenio Sprint (dates to come) will focus on:

- Metadata bundle:
   - JSONSchemas, PIDStore, Records, Indexer, Records-UI, Search, OAIServer, Records-REST
- General documentation
- Framework launch (process, branches, maintenance plan, user experience)