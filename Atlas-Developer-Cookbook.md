## Notes

In react on all pages that pull from wordpress be certain to make everything dynamic and nothing static.

Add these variables to anything that uses fetch:

`export const dynamic = 'force-dynamic';
export const fetchCache = 'only-no-store';
`