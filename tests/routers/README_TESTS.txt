This folder contains router-level tests for the FastAPI application.

Current test files:
- test_register.py: tests user registration flows for v2 users.
- test_auth.py: tests auth login and refresh-token flows.
- test_user_org_project.py: tests organization + user info + project creation flows.

Note: If you add any tests that rely on redis caching, patch `core.oauth2.redis`, `core.utils.redis`, and specific direct imports such as `api.v2.users.list_orgs.redis`.
