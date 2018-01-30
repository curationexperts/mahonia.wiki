The self deposit form has dropdown menus that call on authorities both local and external. The 'Subject' input has been configured to pull in Medical Subject Heading (or [MeSH](https://id.nlm.nih.gov/mesh/)) terms. 'Departments' and 'Degrees' are examples of local, OHSU-specific authorities. 

## Adding an external authority
(like MeSH) OHSU expressed interest in learning how to add AAT, FAST, and LCNAF.

## Updating a local authority

Local authorities are maintained using [YAML](www.yaml.org/start.html) files stored in `config/authorities`. Each file in this directory represents a local authority, and its contents specify the list of terms. As of the `v1.0.0` release of `mahonia`, there are seven local authorities:

  - `degree.yml`
  - `department.yml`
  - `institution.yml`
  - `licenses.yml`
  - `resource_types.yml`
  - `rights_statements.yml`
  - `schools.yml`

Two of these (`rights_statements.yml` and `licenses.yml`) are largely unaltered from the versions shipped with Hyrax `v2.0.0`. The remainder are highly customized (`resource_types.yml`) or unique to the OHSU context.

