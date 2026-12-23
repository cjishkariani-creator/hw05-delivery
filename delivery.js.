
// delivery.js - calculates the delivery fee for an order.
// Rules: Delivery is free for members or orders of 50 GEL or more.
// Otherwise, delivery costs 3 GEL plus 0.5 GEL per kilometer.

// data
const orderTotal = 13;
const distanceKm = 9;
const isMember = false;

// calculation
const standardDeliveryFee = 3 + 0.5 * distanceKm;

// decision
let freeDelivery;

if (isMember || orderTotal >= 50) {
  freeDelivery = true;
} else {
  freeDelivery = false;
}

// result
const deliveryFee = freeDelivery ? 0 : standardDeliveryFee;

if (freeDelivery) {
  console.log(`შეკვეთის ღირებულებაა ${orderTotal} ლარი. მიტანა უფასოა.`);
} else {
  console.log(`შეკვეთის ღირებულებაა ${orderTotal} ლარი. მიტანის საფასურია ${deliveryFee} ლარი.`);
}

