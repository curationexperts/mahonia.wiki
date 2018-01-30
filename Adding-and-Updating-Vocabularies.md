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

These files can be altered to include new terms, or to deactivate old ones (removing terms entirely from production systems is strongly discouraged). The recommended approach to achieve this is to update the vocabulary configuration in the `mahonia` repository, release (tag) a new version, and redeploy. By keeping the vocabularies under source control and controlling release, you will better ensure consistency across versions and deployments.

To add a new term to an existing vocabulary, add a new term entry to the configuration (be sure to take care with correct YAML syntax). Each entry **must** have an `id` and a `term` entry. `id` is the value that uniquely identifies the term, is stored in the repository backend, etc...; while `term` acts as a display term for the default locale.

```yaml
terms:
-  id: AN ID FOR MY NEW SCHOOL
   term: MY NEW SCHOOL                                                                                                                                                                                                                                                                          
-  id: School of Dentistry                                                                                                                                                                                                                                                      
   term: School of Dentistry                                                                                                                                                                                                                                                    
-  id: School of Medicine                                                                                                                                                                                                                                                       
   term: School of Medicine                                                                                                                                                                                                                                                     
-  id: School of Nursing                                                                                                                                                                                                                                                        
   term: School of Nursing                                                                                                                                                                                                                                                      
-  id: School of Public Health                                                                                                                                                                                                                                                  
   term: School of Public Health
```

To disable an existing term, an additional `active` value can be set to `false`. This prevents this term from appearing in forms, effectively deprecating it from use with new items. The remainder of the entry **must** be kept in place to continue to support existing items using this term. Avoid removing term entries unless as part of a planned and organized data migration.

```yaml
terms:
-  id: AN ID FOR MY NEW SCHOOL
   term: MY NEW SCHOOL
   active: false                                                                                                                                                                                                                                                                      
-  id: School of Dentistry                                                                                                                                                                                                                                                      
   term: School of Dentistry                                                                                                                                                                                                                                                    
```