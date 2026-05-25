# Jetpack Compose Student Form

Android აპლიკაცია Jetpack Compose-ით — სტუდენტის სარეგისტრაციო ფორმა უნიკალური დიზაინით.

## ფუნქციონალი

- **OutlinedTextField** — სახელი, გვარი, ელ-ფოსტა
- **RadioButtons** — ფავორიტი მიმართულება (Android, iOS, Web)
- **Switch** — წესებზე და პირობებზე თანხმობა
- **DatePickerDialog** — თარიღის არჩევა (DD/MM/YYYY)
- **ვალიდაცია** — Submit ღილაკზე ყველა ველის შემოწმება + Toast შეტყობინებები

## Demo

<p align="center">
  <img src="demo.gif" alt="Demo" width="1000" />
</p>

## State ცვლადები

| ცვლადი | დანიშნულება |
|--------|------------|
| `nameState` | სახელი |
| `surnameState` | გვარი |
| `emailState` | ელ-ფოსტა |
| `dateState` | დაბადების თარიღი |
| `selectedOption` | არჩეული მიმართულება |
| `isAgreed` | Switch მდგომარეობა |

## ვალიდაციის ლოგიკა

Submit ღილაკი ამოწმებს:
1. ყველა ტექსტური ველი შევსებულია
2. RadioButton-ში არჩეულია ერთი ოპცია
3. Switch აქტიურ მდგომარეობაშია

- პირობები არ სრულდება → Toast: "შეავსეთ ყველა ველი!"
- წარმატება → Toast: "მონაცემები გაიგზავნა!"
