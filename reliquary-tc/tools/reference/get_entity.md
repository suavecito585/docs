---
title: "get_entity"
description: "Read a memory entity by id, by type+name, or by unique name, with its observations and relations."
editUrl: false
---

Read a memory entity by id, by type+name, or by unique name, with its observations and relations. Retired entities are hidden unless include_retired is set. An entity is readable only when its own note (&lt;memory folder>/&lt;type>/&lt;name>.md) is readable under the caller's folder read ACL (readPaths); one that is not reads as 'entity not found', and relations to such entities are omitted. Observations returned are filtered by as_of — a fact is included when valid_from &lt;= as_of and (valid_to is unset or as_of &lt; valid_to). Default as_of is now, so an as_of in the PAST excludes any observation added after that instant, even one that is still open today. Each observation carries an `observation_id`: to correct or retire a fact (keyed or not), pass it to update_observation. response_format=concise returns each observation as \{observation_id, text, key?\} (plus valid_to and superseded_by when set) and omits vault_path when null, created_at, updated_at and as_of.

| | |
|---|---|
| **Domain** | knowledge |
| **Scopes** | `read:memory` |
| **Access** | read |
| **Tags** | `read-only`, `domain:knowledge` |
| **Profile** | core, full |

## Annotations {#annotations}

| Annotation | Value |
|---|---|
| Read-only | yes |
| Destructive | no |
| Idempotent | no |
| Accepts an idempotency key | no |

`Idempotent` is the advisory MCP `idempotentHint`. `Destructive` is also `yes` for a tool that
asks for confirmation only on some calls.

## Confirmation (human in the loop) {#confirmation-human-in-the-loop}

No human confirmation is required to call this tool.

## Input {#input}

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `vault` | `string` |  | — | Vault id. May be omitted when only one vault is available. length 1–64; pattern `^[a-z0-9_-]+$` |
| `entity_id` | `string` |  | — | — |
| `type` | `string` |  | — | — |
| `name` | `string` |  | — | — |
| `include_retired` | `boolean` |  | `false` | — |
| `as_of` | `integer \| string` |  | — | — |
| `timezone` | `string` |  | — | IANA time zone a phrase as_of is read in, for example Europe/Berlin. When omitted, the server's tools.defaults.timezone applies (shipped default UTC). It does not change a numeric as_of. length 1–64 |
| `response_format` | `enum` |  | — | concise returns only the high-signal fields; detailed (the shipped default) returns the full payload. Errors and safety warnings are never trimmed. When omitted, the server's tools.defaults.responseFormat applies. One of: `"concise"`, `"detailed"` |
| `verbosity` | `enum` |  | — | Legacy alias for response_format: terse = concise, full = detailed. One of: `"full"`, `"terse"` |

## Output {#output}

| Field | Type | Always present | Description |
|---|---|---|---|
| `entity_id` | `string` | yes | — |
| `type` | `string` | yes | — |
| `name` | `string` | yes | — |
| `status` | `enum` | yes | One of: `"active"`, `"retired"` |
| `observations` | `object[]` | yes | — |
| `observations[].observation_id` | `string` | yes | — |
| `observations[].text` | `string` | yes | — |
| `observations[].key` | `string \| null` |  | — |
| `observations[].valid_from` | `number` |  | — |
| `observations[].valid_to` | `number \| null` |  | — |
| `observations[].superseded_by` | `string \| null` |  | — |
| `relations` | `object[]` | yes | — |
| `relations[].target_id` | `string` | yes | — |
| `relations[].target_name` | `string` | yes | — |
| `relations[].target_type` | `string` | yes | — |
| `relations[].relation_type` | `string` | yes | — |
| `relations[].direction` | `enum` | yes | One of: `"out"`, `"in"` |
| `vault_path` | `string \| null` |  | — |
| `created_at` | `number` |  | — |
| `updated_at` | `number` |  | — |
| `as_of` | `number` |  | — |
| `as_of_resolved` | `object` |  | — |
| `as_of_resolved.as_of` | `number` | with parent | — |
| `as_of_resolved.start` | `number` | with parent | — |
| `as_of_resolved.end` | `number` | with parent | — |
| `as_of_resolved.timezone` | `string` | with parent | — |

## Related tools {#related-tools}

Other tools in the `knowledge` domain: [`add_observation`](/reliquary-tc/tools/reference/add_observation/), [`audit_provenance`](/reliquary-tc/tools/reference/audit_provenance/), [`close_goal`](/reliquary-tc/tools/reference/close_goal/), [`commit_capture`](/reliquary-tc/tools/reference/commit_capture/), [`commit_wiki_page`](/reliquary-tc/tools/reference/commit_wiki_page/), [`create_entity`](/reliquary-tc/tools/reference/create_entity/), [`delete_entity`](/reliquary-tc/tools/reference/delete_entity/), [`diagnose_retrieval`](/reliquary-tc/tools/reference/diagnose_retrieval/), [`draft_wiki_page`](/reliquary-tc/tools/reference/draft_wiki_page/), [`end_session`](/reliquary-tc/tools/reference/end_session/), [`enqueue_capture`](/reliquary-tc/tools/reference/enqueue_capture/), [`episode_stats`](/reliquary-tc/tools/reference/episode_stats/), [`explain_answer`](/reliquary-tc/tools/reference/explain_answer/), [`find_existing_page`](/reliquary-tc/tools/reference/find_existing_page/), [`gap_report`](/reliquary-tc/tools/reference/gap_report/), [`get_session_traces`](/reliquary-tc/tools/reference/get_session_traces/), [`knowledge_challenge`](/reliquary-tc/tools/reference/knowledge_challenge/), [`link_entities`](/reliquary-tc/tools/reference/link_entities/), [`lint_wiki`](/reliquary-tc/tools/reference/lint_wiki/), [`list_capture_queue`](/reliquary-tc/tools/reference/list_capture_queue/), [`list_contradictions`](/reliquary-tc/tools/reference/list_contradictions/), [`list_goals`](/reliquary-tc/tools/reference/list_goals/), [`note_quality_report`](/reliquary-tc/tools/reference/note_quality_report/), [`plur_get`](/reliquary-tc/tools/reference/plur_get/), [`plur_recall`](/reliquary-tc/tools/reference/plur_recall/), [`plur_recall_hybrid`](/reliquary-tc/tools/reference/plur_recall_hybrid/), [`plur_similarity_search`](/reliquary-tc/tools/reference/plur_similarity_search/), [`query_entity_graph`](/reliquary-tc/tools/reference/query_entity_graph/), [`record_retrieval_feedback`](/reliquary-tc/tools/reference/record_retrieval_feedback/), [`reflect`](/reliquary-tc/tools/reference/reflect/), [`rename_entity`](/reliquary-tc/tools/reference/rename_entity/), [`session_bootstrap`](/reliquary-tc/tools/reference/session_bootstrap/), [`set_goal`](/reliquary-tc/tools/reference/set_goal/), [`start_session`](/reliquary-tc/tools/reference/start_session/), [`unlink_entities`](/reliquary-tc/tools/reference/unlink_entities/), [`update_observation`](/reliquary-tc/tools/reference/update_observation/), [`vault_context`](/reliquary-tc/tools/reference/vault_context/), [`vault_graph_search`](/reliquary-tc/tools/reference/vault_graph_search/), [`work_episode_chain`](/reliquary-tc/tools/reference/work_episode_chain/), [`work_episodes`](/reliquary-tc/tools/reference/work_episodes/), [`work_forget`](/reliquary-tc/tools/reference/work_forget/), [`work_result`](/reliquary-tc/tools/reference/work_result/), [`work_search`](/reliquary-tc/tools/reference/work_search/).

Back to the [tool catalog](/reliquary-tc/tools/tool-catalog/).
