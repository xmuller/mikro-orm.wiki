## Notes

* autoincremented / managed field should not be required in various place of the API
* lazy or hidden properties should be reflected accordingly inside the API
* the definition type for factories should be more specific
* fields and populate should behave according to properties options

ref: `ProbablyOptionalProps`, `IsOptional`, `RequiredKeys`, `EntityData`, `RequiredEntityData`

Instead of a complete new typescript API we could also add the possible to just Omit some keys when using repositories. But the EntityManager will still suffer and require user intervention