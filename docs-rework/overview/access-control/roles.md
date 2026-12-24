---
diataxis: reference
tab: overview
---

# Roles

Once a user is created, roles can be assigned in the **Users and Roles** application by any user who holds the **Organisation Administrator** role. The system account `root@genestack.com` has this role by default. On its **Users** tab you change the roles of one user at a time, and on its **Roles** tab you add users to a role or remove them. Both tabs show a short description of each role.

These are platform roles, assigned to individual users across the whole instance. They are separate from group roles (group member and group admin), which apply within a single group; see [Groups](groups.md).

| Role | Actions | Recommendation |
| --- | --- | --- |
| Organisation Administrator | Manage roles; create and deactivate users; change user passwords | Powerful system-level role. Assign only to a few trusted administrators. |
| Template Administrator | Create new templates; alter existing templates; delete templates through the API or the ODM SDK | Changes affect all users. Assign only to responsible Data Owners. |
| Catalogue Administrator | Set the desired list and order of facets in the Study Browser | Changes affect all users. Assign only to responsible Data Owners. |
| Group Administrator | Access and manage all groups, even without admin or membership rights | Use primarily for integration purposes. |
| Ownership Recovery Administrator | List studies whose owner is deactivated; assign them a new owner through the API | Reassigns studies regardless of sharing. Assign only to administrators who handle user offboarding. |
| Orphan Data Administrator | List and delete detached objects through the API | Deletion is irreversible. Assign only to administrators responsible for data cleanup. |
| Transformation Configuration Administrator | Create, update, and archive transformation configurations through the API | Configurations are reused across jobs. Assign only to users who maintain ingestion pipelines. |
| Reference Data Administrator | Delete reference genomes and dictionaries through the API | Deletion is irreversible and affects all users. Assign only to responsible Data Owners. |
| LLM Providers Administrator | Add, edit and disable the LLM providers users choose from for Harmonise, and set their models | Grants no access to study content, metadata, or files. A provider's base URL receives the API keys of the Curators who choose it, so assign it only to trusted administrators who do not start Harmonise runs themselves. |
| Audit Log Administrator | Search and review audit events across the platform via the API | Grants no access to study content, metadata, or files. Only an **Organisation Administrator** can assign it, and it is never assigned automatically. |

## Related

- [Assign and remove roles](../../admin/manage-users/assign-and-remove-roles.md), the workflow for assigning and removing roles.
- [Groups](groups.md), how group roles differ from platform roles.
- [About audit logs](../../odm-api/admin/audit/about-audit-logs.md), what the **Audit Log Administrator** role gives access to.
- [Delete data](../../odm-api/admin/delete-data.md), which role deletes which kind of object.
- [Recover study ownership](../../odm-api/admin/recover-study-ownership.md), what the **Ownership Recovery Administrator** role is for.
- [Manage LLM providers](../../admin/manage-users/manage-llm-providers.md), what the **LLM Providers Administrator** role is for.
