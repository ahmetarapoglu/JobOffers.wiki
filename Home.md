Welcome to the JobOffers wiki!
        <div class="p-grid p-nogutter p-justify-between" style="margin-bottom: 10px;">
            <button pButton pRipple label="Save" icon="pi pi-check" class="next p-d-inline-block"
                (click)="onSubmit()" [disabled]="form?.invalid"></button>
            <button pButton pRipple label="Cancel" icon="pi pi-times" class=" cancel p-button-danger"
                (click)="cancel()"></button>
        </div>