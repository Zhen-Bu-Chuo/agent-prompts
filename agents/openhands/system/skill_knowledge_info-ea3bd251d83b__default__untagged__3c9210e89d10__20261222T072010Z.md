---
agent: openhands
prompt_id: skill_knowledge_info-ea3bd251d83b
module: system
variant: default
upstream_repository: OpenHands/software-agent-sdk
upstream_version: null
package_name: openhands-sdk
package_version: null
source_ref: main
source_commit: 3c9210e89d1037d7371681409e040a0b59a7f252
source_path: openhands-sdk/openhands/sdk/context/prompts/templates/skill_knowledge_info.j2
source_symbol: document
source_lines:
- 1
- 12
source_permalink: https://github.com/OpenHands/software-agent-sdk/blob/3c9210e89d1037d7371681409e040a0b59a7f252/openhands-sdk/openhands/sdk/context/prompts/templates/skill_knowledge_info.j2#L1-L12
source_committed_at: '2026-12-21T12:01:55Z'
release_published_at: null
fetched_at: '2026-12-22T07:20:10Z'
extractor_version: 1.0.3
content_sha256: 6e8a84b0022ccc9d82cbb65ced47c52dbc125e01726d9e2653c602096fb35d87
license: MIT
source_kind: template_document
extraction_notes: Original standalone template; runtime placeholders are preserved.
---
{% for agent_info in triggered_agents %}
<EXTRA_INFO>
The following information has been included based on a keyword match for "{{ agent_info.trigger }}".
It may or may not be relevant to the user's request.
{% if agent_info.location %}
Skill location: {{ agent_info.location }}
(Use this path to resolve relative file references in the skill content below)
{% endif %}

{{ agent_info.content }}
</EXTRA_INFO>
{% endfor %}
