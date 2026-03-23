<script lang="ts">
	import { styleButton, styleH3, styleInput } from '$lib/styles';
</script>

<label for="addressLine1" class="{styleH3} mt-4 block">Street Address</label>
<input
	placeholder="1234 Main St (Line 1)"
	type="text"
	name="addressLine1"
	id="addressLine1"
	autocomplete="shipping street-address webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<input
	placeholder="Apt 4B (Line 2, optional)"
	type="text"
	name="addressLine2"
	id="addressLine2"
	autocomplete="shipping address-level4 webauthn"
	class="{styleInput} mt-1 w-full font-jua"
/>
<label for="zipCode" class="{styleH3} mt-4 block">Zip Code</label>
<input
	placeholder="10001"
	type="text"
	name="zipCode"
	id="zipCode"
	autocomplete="shipping zip-code"
	required
	class="{styleInput} w-full font-jua"
/>
<label for="city" class="{styleH3} mt-4 block">City</label>
<input
	placeholder="Paris"
	type="text"
	name="city"
	id="city"
	autocomplete="shipping address-level2 webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<label for="state" class="{styleH3} mt-4 block">State / Province</label>
<input
	placeholder="Washington"
	type="text"
	name="state"
	id="state"
	autocomplete="shipping address-level1 webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<label for="country" class="{styleH3} mt-4 block">Country / Region</label>
<input
	placeholder="Canada"
	type="text"
	name="country"
	id="country"
	autocomplete="shipping country-name webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<label for="email" class="{styleH3} mt-4 block">Email</label>
<input
	placeholder="me@hack.club"
	type="text"
	name="email"
	id="email"
	autocomplete="shipping email webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<label for="fullName" class="{styleH3} mt-4 block">Full Name</label>
<input
	placeholder="Orpheus Club"
	type="text"
	name="fullName"
	id="fullName"
	autocomplete="shipping name webauthn"
	required
	class="{styleInput} w-full font-jua"
/>
<input type="submit" class="{styleButton} mt-8 block w-full" value="Place Order" />
